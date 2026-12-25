# Clans Fight

A C++ simulation of clans whose groups move between areas, fight, trade and unite.

## Model
- **World:** manages clans and areas.
- **Clan:** a set of groups, with friendships and clan unification.
- **Area:** an abstract class with three types (`Plain`, `River`, `Mountain`), each with its own rules when a group arrives or leaves.
- **MtmSet:** a templated set with iterators.

## C++ concepts
Polymorphism, `std::shared_ptr`, custom exceptions, operator overloading, templates and STL containers.

## Main operations
`addClan`, `addArea`, `addGroup`, `makeReachable`, `moveGroup`, `makeFriends`, `uniteClans`, `printGroup`, `printClan`

## Tests
Unit tests are in `test/`.

## Background
Technion programming course project.
