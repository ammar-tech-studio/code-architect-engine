---
name: fastapi-clean-architecture-repository
description: "A layered FastAPI architecture where domain entities and use-cases stay framework-agnostic, async repositories abstract persistence behind Protocol interfaces, FastAPI's Depends injects concrete implementations only at the adapter layer, an"
---

# FastAPI Clean Architecture with Async Repository, DI, and Pydantic v2 Validation

- **Category:** `backend-architecture`
- **Verification:** Passed isolated AST & runtime sandbox execution in GitHub Actions.

## Architectural Summary

Structure FastAPI apps into four layers (domain, use-cases, adapters, infrastructure). Define async repository Protocols in the domain, implement them with async drivers in infrastructure, and inject them via FastAPI Depends at the route layer only. Use-cases orchestrate domain rules and receive repositories as arguments. Pydantic v2 DTOs validate the API contract at the boundary, while business invariants live in use-cases. Keep every repository method async to avoid blocking the event loop, and scope DB sessions per request through async generator dependencies.

## Verified Best Practices

- Define repository interfaces as typing.Protocol in the domain layer so inner layers never import FastAPI, SQLAlchemy, or Pydantic.
- Make every repository method async and use async drivers (asyncpg, SQLAlchemy 2.0 async, motor) to avoid blocking the event loop.
- Inject concrete repositories only at the adapter layer via FastAPI Depends; use-cases accept the Protocol type as a plain argument.
- Use async generator dependencies (yield) to manage per-request DB session lifecycle and guarantee cleanup.
- Keep Pydantic v2 models at the API boundary for contract validation; put business invariants (uniqueness, cross-entity rules) in use-cases.
- Use field_validator and model_config in Pydantic v2 instead of the deprecated v1 validator and Config inner class.
- Map domain entities to Pydantic response models before returning from routes to avoid leaking ORM types or internal fields.
- Wrap multi-step use-case logic in a unit-of-work / transaction boundary (async with session.begin()) to keep state consistent.
- Raise domain-level exceptions (ValueError, custom errors) in use-cases and translate them to HTTPException only in the adapter layer.
- Avoid creating heavy resources (engines, sessions) inside route handlers; let dependencies own their lifecycle.

## Verified Reference Code

See runnable example at [verified_example.py](./examples/verified_example.py).

```python
import asyncio
from dataclasses import dataclass, field
from datetime import datetime, timezone
from typing import List, Optional, Protocol


# ---------- Domain layer ----------
@dataclass
class User:
    id: Optional[int]
    username: str
    email: str
    full_name: str
    created_at: str = field(default_factory=lambda: datetime.now(timezone.utc).isoformat())


class IUserRepository(Protocol):
    async def get_by_id(self, user_id: int) -> Optional[User]: ...
    async def get_by_email(self, email: str) -> Optional[User]: ...
    async def list(self) -> List[User]: ...
    async def add(self, user: User) -> User: ...
    async def update(self, user: User) -> None: ...
    async def delete(self, user_id: int) -> None: ...


# ---------- Infrastructure layer ----------
class InMemoryUserRepository:
    def __init__(self) -> None:
        self._store: dict[int, User] = {}
        self._next_id = 1

    async def get_by_id(self, user_id: int) -> Optional[User]:
        return self._store.get(user_id)

    async def get_by_email(self, email: str) -> Optional[User]:
        for u in self._store.values():
            if u.email == email:
                return u
        return None

    async def list(self) -> List[User]:
        return list(self._store.values())

    async def add(self, user: User) -> User:
        user.id = self._next_id
        self._next_id += 1
        self._store[user.id] = user
        return user

    async def update(self, user: User) -> None:
        if user.id not in self._store:
            raise KeyError(user.id)
        self._store[user.id] = user

    async def delete(self, user_id: int) -> None:
        self._store.pop(user_id, None)


# ---------- Validation (mimics Pydantic v2 contract) ----------
class ValidationError(ValueError):
    pass


class CreateUserDTO:
    def __init__(self, username: str, email: str, full_name: str) -> None:
        if not (3 <= len(username) <= 30):
            raise ValidationError("username length must be between 3 and 30")
        if " " in username:
            raise ValidationError("username cannot contain spaces")
        if "@" not in email or "." not in email.split("@")[-1]:
            raise ValidationError("invalid email address")
        if len(full_name) < 5:
            raise ValidationError("full_name must be at least 5 characters")
        self.username = username
        self.email = email
        self.full_name = full_name


# ---------- Use-case layer ----------
async def create_user(repo: IUserRepository, dto: CreateUserDTO) -> User:
    existing = await repo.get_by_email(dto.email)
    if existing is not None:
        raise ValueError("Email already registered")
    user = User(id=None, username=dto.username, email=dto.email, full_name=dto.full_name)
    return await repo.add(user)


# ---------- Adapter layer (DI) ----------
async def get_user_repo():
    repo = InMemoryUserRepository()
    try:
        yield repo
    finally:
        pass


# ---------- Test ----------
async def main() -> None:
    agen = get_user_repo()
    repo = await agen.__anext__()
    try:
        dto = CreateUserDTO("alice", "alice@example.com", "Alice Smith")
        user = await create_user(repo, dto)
        assert user.id == 1
        assert user.username == "alice"
        assert user.email == "alice@example.com"

        # Duplicate email must be rejected by the use-case
        try:
            await create_user(repo, CreateUserDTO("bob", "alice@example.com", "Bob Jones"))
            raise AssertionError("duplicate email should have raised")
        except ValueError as exc:
            assert "already registered" in str(exc)

        # Validation failures
        for bad in [
            ("ab", "x@y.com", "Short"),
            ("has space", "x@y.com", "Valid Name"),
            ("validname", "not-an-email", "Valid Name"),
            ("validname", "x@y.com", "abc"),
        ]:
            try:
                CreateUserDTO(*bad)
                raise AssertionError(f"expected ValidationError for {bad}")
            except ValidationError:
                pass

        # List
        users = await repo.list()
        assert len(users) == 1

        # Get by id
        fetched = await repo.get_by_id(1)
        assert fetched is not None and fetched.email == "alice@example.com"

        # Update
        fetched.full_name = "Alice S. Smith"
        await repo.update(fetched)
        updated = await repo.get_by_id(1)
        assert updated is not None and updated.full_name == "Alice S. Smith"

        # Delete
        await repo.delete(1)
        assert await repo.get_by_id(1) is None
        assert await repo.list() == []
    finally:
        await agen.aclose()


asyncio.run(main())
print("OK")
```

## Sources

- <https://github.com/ivan-borovets/fastapi-clean-example>
- <https://dev.to/abhishekninja_writer/building-production-grade-apis-with-fastapi-async-patterns-pydantic-v2-and-clean-architecture-be0>
- <https://medium.com/@estretyakov/fastapi-clean-architecture-a-production-ready-template-walkthrough-cae6306da199>
- <https://meshworld.in/blog/cheatsheets/fastapi-pydantic-v2/>
- <https://medium.com/@ovindupathirana554/building-scalable-python-services-fastapi-with-clean-architecture-a31a0db6c923>
