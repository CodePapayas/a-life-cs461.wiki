# Team Standards

## Team Communication Standards
### Synchronous Communication
The team will use Discord for synchronous meetings via voice chat.
### Ascynchronous Communication
The team will use discord text channels. Direct pings should be responded to within 48 hours. Vacations and unavailability should be communicated well in advance.
### Communicating with Respect
The team will commit to respectful communication at all times. If conflicts arise, team members will seek mediation from a third-party, either another team member or a member of the teaching staff at Oregon State University.

## Coding Standards

All standard coding conventions for respective languages should be maintained, save for a few exceptions for standardization and uniformity.

Lines must not exceed 80 characters.

Formatting is as follows:

- Classes: PascalCase

- Functions: (Public) camelCase, (Private) snake_case

- Variables: (Constants) CAPS, (Globals & Locals) snake_case
	
Variable assignments should be aligned when close to other variables for visibility

Citation comments are denoted with '/*... */'

Original comments are denoted with '//...'

Classes and functions should have comments summarizing the purpose or contents of the class/function, with listed parameter inputs and outputs.

	class FooBar{
		// example class for formatting demonstration
		const double FOO = 	3.1416;
		float foo_bar = 	25.0f;
	
		struct Vector2{
			int x, y;
		}
	
		double badFoo(){
			// Description: 
			// Inputs: 		
			// Outputs: 	
		
		}
	}

## Testing Plan & How to Run Tests

- Testing - Doctest
- Linting - clang-tidy


## Branching & Release

For branching and releasing, GitHub will be the go-to platform for the project.

Branching occurs for feature development purposes, going through testing and verification before being pushed to the main branch.

## Coding Review

Code review occurs after testing and before merging, in order to potentially catch any potential issues missed during the linting and testing, or to identify areas of optimization or needed clarity.

## CI/CD

### Overview

Automated quality assurance and testing pipeline ensuring code quality and correctness.

### Pipelines

**Linting (lint.yml)**
- Static analysis via clang-tidy
- Fails on errors, warnings informational
- Triggers: PR, push to main

**Testing (test.yml)**
- GCC 13, Ubuntu, Debug build with coverage
- doctest framework for engine logic
- lcov coverage generation → Codecov reporting
- Triggers: PR, push to main

### Dependencies

- vcpkg: SDL3, OpenGL headers (cached)
- Submodule: Dear ImGui
- Standard library + custom NN implementation (3-layer tanh, forward pass only)

### Scope

Tests cover engine logic only. Graphics/rendering excluded (requires visual validation).