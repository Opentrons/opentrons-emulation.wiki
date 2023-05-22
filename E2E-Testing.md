
All test logic is now encapsulated inside dataclasses that extend the `ResultsABC` Abstract Dataclass copied below.

**Note:**
For the remainder of this document, dataclasses that extend `ResultsABC` will be referred to as **Result Objects**

```python
@dataclass
class ResultABC(ABC):
    """ABC for all e2e testing results.

    Requires classes extending it to define methods, get_expected_results and get_actual_results.
    """

    @classmethod
    @abstractmethod
    def get_expected_results(
        cls: Type["ResultABC"], system_test_def: SystemTestDefinition
    ) -> "ResultABC":
        """Returns instance of class containing expected results for the test."""
        ...

    @classmethod
    @abstractmethod
    def get_actual_results(
        cls: Type["ResultABC"], system_under_test: E2EHostSystem
    ) -> "ResultABC":
        """Returns instance of class containing actual results for the test."""
        ...
```

## How Result Objects Work/Implementing Your Own Result Objects

All **Results Objects**, at the very least, consist of the following 3 pieces:
- Fields to validate
- Expected results generation logic
- Actual results retrieval logic 

### Fields to Validate

**Description**

The first thing always figured out when writing a test is, "What the heck am I testing"?
To define what you are testing on a **Results Object**, add fields on your dataclass. These fields can be anything, from just simple name or existence validation, to full container inspection. 

**Example**

Here is a minimal example where we are validating the container names for the robot as well as any thermocyclers.

```python
from dataclasses import dataclass
from typing import Set
from tests.e2e.results.results_abc import ResultABC

@dataclass
class ContainerNameValidation(ResultABC):
    robot_name: str
    thermocycler_names: Set[str]
```

### Expected Results Generation Logic

**Description**

Now that we have defined what we want to test. We need to define what we expect the actual values to be. This is done by using the `get_expected_results` method. Results can be defined by constants or generated with logic in the method. The method should construct an instance of your `Result Object` and return it

**Example**

Continuing off the previous example before lets define what our expected results are. For this example we will set the 

```python
from dataclasses import dataclass
from typing import Set, Type

from tests.e2e.docker_interface.e2e_system import E2EHostSystem
from tests.e2e.results.results_abc import ResultABC
from tests.e2e.test_definition.system_test_definition import SystemTestDefinition

THERMOCYCLER_1_NAME_CONST = "icy-hot"
THERMOCYCLER_2_NAME_CONST = "i-like-being-loud"

@dataclass
class ContainerNameValidation(ResultABC):
    robot_name: str
    thermocycler_names: Set[str]

    @classmethod
    def get_expected_results(
        cls: Type["ContainerNameValidation"], system_test_def: SystemTestDefinition
    ) -> "ContainerNameValidation":
        """Validate each emulator has their binary volume mounted."""
        robot_name = (
            "Flexalicious"
            if system_test_def.ot3_firmware_builder_created
            else "Oh-Tee-Two"
        )

        return cls(
            robot_name=robot_name,
            thermocycler_names={
                THERMOCYCLER_1_NAME_CONST,
                THERMOCYCLER_2_NAME_CONST,
            }
        )
```

### Actual Results Retrieval Logic

**Description**

We now know what we are testing and what we expect the results to be. Now we need to load the counterpart values from the actual running Docker system using the passed `E2EHostSystem` object.

**Example**

```python

from dataclasses import dataclass
from typing import Set, Type

from tests.e2e.docker_interface.e2e_system import E2EHostSystem
from tests.e2e.helper_functions import get_container_names
from tests.e2e.results.results_abc import ResultABC
from tests.e2e.test_definition.system_test_definition import SystemTestDefinition



THERMOCYCLER_1_NAME_CONST = "icy-hot"
THERMOCYCLER_2_NAME_CONST = "i-like-being-loud"

@dataclass
class ContainerNameValidation(ResultABC):
    robot_name: str
    thermocycler_names: Set[str]

    @classmethod
    def get_expected_results(
        cls: Type["ContainerNameValidation"], system_test_def: SystemTestDefinition
    ) -> "ContainerNameValidation":
        """Validate each emulator has their binary volume mounted."""
        robot_name = (
            "Flexalicious"
            if system_test_def.ot3_firmware_builder_created
            else "Oh-Tee-Two"
        )

        return cls(
            robot_name=robot_name,
            thermocycler_names={
                THERMOCYCLER_1_NAME_CONST,
                THERMOCYCLER_2_NAME_CONST,
            }
        )

    @classmethod
    def get_actual_results(
        cls: Type["ContainerNameValidation"], system_under_test: E2EHostSystem
    ) -> "ContainerNameValidation":
        """Get all volumes for each container."""
        thermocycler_containers = (
            system_under_test.module_containers.hardware_emulation_thermocycler_modules +
            system_under_test.module_containers.firmware_emulation_thermocycler_modules
        )

        return cls(
            robot_name=system_under_test.default_containers.robot_server.name,
            thermocycler_names=get_container_names(thermoycycler_containers)
        )
```