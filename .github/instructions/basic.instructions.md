---
applyTo: '**'
---

# Project Coding Standards

## General Guidelines
- Use TypeScript
- Use PNPM and Vite
- Follow functional programming patterns when possible
- Prefer composition over inheritance
- Write comprehensive JSDoc comments for all public APIs
- Ensure code is clean and well-organized
- Use https://daisyui.com/ as a component library
- Document all components and utilities
- Ensure accessibility best practices are followed
- Use meaningful names for all variables and functions
- Avoid using magic numbers and strings
- Use zustand if its needed
- The project must be easily maintainable and scalable
- The project must run in github pages
- Use the best practices and explain everything clearly as comments
- The project uses react 19
- Use TypeScript for type safety and better developer experience
- Follow best practices for state management
- Leverage React hooks for managing component state and side effects

## Testing Requirements
- Include unit tests for all business logic
- Use Vite test for testing framework
- Aim for 90%+ code coverage
- Write integration tests for API endpoints
- Include end-to-end tests for critical user flows
- Test all user interactions thoroughly
- Create mocks and snapshots for all components if its needed

## Error Handling
- Always use proper error boundaries in React components
- Log errors with structured logging
- Return meaningful error messages to users
- Handle async operations with proper try-catch blocks
- Use fallback UI for error states
- Use error boundaries to catch and handle errors gracefully