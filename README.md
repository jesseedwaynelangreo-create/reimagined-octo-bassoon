# 🧟 Zombie Boarding Pass Game

A Python game implementing the four core aspects of Object-Oriented Programming (OOP): **Inheritance**, **Polymorphism**, **Data Abstraction**, and **Encapsulation**.

## 📖 Overview

This game simulates a chaotic airport boarding scenario where humans and zombies must board a flight together. The game mechanics enforce zombie containment rules while demonstrating fundamental OOP principles.

## 🎮 Game Features

- **Dynamic Passenger System**: Create human and zombie passengers with unique behaviors
- **Priority-Based Boarding**: Passengers board in order based on their threat level
- **Zombie Containment**: Zombies must be contained before boarding
- **Security Screening**: Polymorphic security checks based on passenger type
- **Real-time Boarding Simulation**: Watch passengers board with seat assignments

## 🏗️ OOP Concepts Demonstrated

### 1. **Inheritance** 
```python
class HumanBoardingPass(BoardingPass):     # Inherits from BoardingPass
    def get_boarding_priority(self) -> int:
        return 1 if self._has_priority else 5

class ZombieBoardingPass(BoardingPass):    # Inherits from BoardingPass
    def get_boarding_priority(self) -> int:
        return 10 + (self._infection_level // 10)
```
Both `HumanBoardingPass` and `ZombieBoardingPass` inherit from the abstract `BoardingPass` class, reusing common functionality like seat assignment.

### 2. **Polymorphism**
```python
@abstractmethod
def get_boarding_priority(self) -> int:
    pass  # Different implementation for each subclass

@abstractmethod
def get_description(self) -> str:
    pass  # Different behavior based on passenger type
```
Methods behave differently depending on the object type. Humans have standard priority, while zombies get lower priority based on infection level.

### 3. **Encapsulation**
```python
class Passenger:
    def __init__(self, name: str, passenger_id: str, passenger_type: PassengerType):
        self._name = name                    # Private attribute (convention)
        self._boarding_pass = None           # Hidden internal state
        self._boarded = False
    
    @property
    def name(self) -> str:                   # Controlled access via property
        return self._name
    
    def set_boarding_pass(self, boarding_pass: BoardingPass) -> bool:
        if self._boarding_pass is not None:  # Validation logic
            return False
        self._boarding_pass = boarding_pass
        return True
```
Internal state is protected with private attributes (prefixed with `_`). Access is controlled through property decorators and validated setter methods.

### 4. **Data Abstraction**
```python
from abc import ABC, abstractmethod

class BoardingPass(ABC):
    @abstractmethod
    def get_boarding_priority(self) -> int:
        pass
    
    @abstractmethod
    def get_description(self) -> str:
        pass
```
The abstract base class `BoardingPass` defines a clean interface without exposing implementation details. Subclasses provide concrete implementations while hiding complexity.

## 🚀 Running the Game

```bash
python game.py
```

### Expected Output
```
🧟 ZOMBIE BOARDING PASS SIMULATOR 🛫
==================================================
Demonstrating OOP Concepts:
  • Inheritance: HumanBoardingPass & ZombieBoardingPass inherit from BoardingPass
  • Polymorphism: get_boarding_priority() behaves differently per type
  • Encapsulation: Private attributes (_name, _infection_level) with property access
  • Data Abstraction: Abstract base class BoardingPass defines interface
==================================================

📋 ADDING PASSENGERS TO FLIGHT

✓ Alice Johnson (human)
✓ Bob Smith (human)
✓ Zack (Zombie) (zombie)
...

🛫 BOARDING FLIGHT ZB-666
==================================================
✓ Human passenger (standard) - Flight ZB-666 cleared through security
✓ Alice Johnson boarded at seat 1A
  Human passenger (standard) - Flight ZB-666
...
```

## 📁 File Structure

```
reimagined-octo-bassoon/
├── game.py       # Main game implementation
└── README.md     # This file
```

## 🎓 Learning Outcomes

After running and studying this code, you will understand:

1. **How inheritance reduces code duplication** - Both boarding pass types inherit `board()` and seat assignment
2. **How polymorphism enables flexible design** - Security checks work with any passenger type
3. **How encapsulation protects data** - Private attributes prevent invalid state changes
4. **How abstraction simplifies complex systems** - Abstract base classes define clear contracts

## 🧟 Game Rules

- **Humans**: Priority 1-5 (board first)
- **Zombies**: Priority 10-19 based on infection level (board last)
- **Containment**: Zombies with <50% infection can be contained and boarded
- **Security**: Only contained zombies pass security checks

## ✨ Potential Extensions

- Add more passenger types (e.g., infected humans)
- Implement zombie escape mechanics
- Add difficulty levels
- Create a GUI version
- Add multiplayer support
- Implement pathfinding for zombies on the plane

---

**Created**: 2026-03-30 12:29:09
**Course**: OOP Fundamentals in Python