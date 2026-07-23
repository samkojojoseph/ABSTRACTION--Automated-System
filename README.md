# ABSTRACTION--Automated-System
Using idea of abstraction in python to create an automated system for umatfrom abc import ABC, abstractmethod


# Abstract Class
class BuildingSystem(ABC):

    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass

    @abstractmethod
    def status(self):
        pass


# Child Classes
class AirConditioningSystem(BuildingSystem):

    def start(self):
        print("Air Conditioning System started.")

    def stop(self):
        print("Air Conditioning System stopped.")

    def status(self):
        print("Air Conditioning System is running normally.")


class LightingSystem(BuildingSystem):

    def start(self):
        print("Lighting System started.")

    def stop(self):
        print("Lighting System stopped.")

    def status(self):
        print("Lighting System is operating normally.")


class SecuritySystem(BuildingSystem):

    def start(self):
        print("Security System activated.")

    def stop(self):
        print("Security System deactivated.")

    def status(self):
        print("Security System is monitoring the building.")


class FireAlarmSystem(BuildingSystem):

    def start(self):
        print("Fire Alarm System activated.")

    def stop(self):
        print("Fire Alarm System deactivated.")

    def status(self):
        print("Fire Alarm System is ready.")


# Store systems
systems = [
    AirConditioningSystem(),
    LightingSystem(),
    SecuritySystem(),
    FireAlarmSystem()
]

while True:
    print("\n===== UMaT Auditorium Automation System =====")
    print("1. Air Conditioning System")
    print("2. Lighting System")
    print("3. Security System")
    print("4. Fire Alarm System")
    print("5. Start All Systems")
    print("6. Stop All Systems")
    print("7. Exit")

    choice = int(input("Select an option: "))

    if choice == 7:
        print("Program terminated.")
        break

    elif choice == 5:
        print("\nStarting all systems...")
        for system in systems:
            system.start()

    elif choice == 6:
        print("\nStopping all systems...")
        for system in systems:
            system.stop()

    elif 1 <= choice <= 4:
        system = systems[choice - 1]

        print("\n1. Start")
        print("2. Stop")
        print("3. Status")

        action = int(input("Choose an action: "))

        if action == 1:
            system.start()
        elif action == 2:
            system.stop()
        elif action == 3:
            system.status()
        else:
            print("Invalid action!")

    else:
        print("Invalid option!")
