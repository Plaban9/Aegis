# Architecture Notes

## Why ECS?

Traditional object-oriented game architectures often suffer from:

- Poor cache locality
- Complex inheritance hierarchies
- Reduced scalability

ECS separates:

Entity -> Identity

Component -> Data

System -> Behaviour

This improves data accessibility and enables more efficient processing patterns.

---

## Core Concepts

Entity
- Unique identifier

Component
- Plain data

System
- Operates on collections of components

World
- Owns entities, components, and systems