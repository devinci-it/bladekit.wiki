# `Devinci\Bladekit\Services`

#### Overview

Bladekit is a powerful toolkit designed to enhance Laravel applications, particularly in managing Blade templates and console commands. The `Devinci\Bladekit\Services` namespace serves as a comprehensive collection of services encapsulating various tasks performed by the BladekitServiceProvider, ensuring modularity and maintainability.

#### Core Components

1. **BladekitCommandRegistrar**: This class is the cornerstone of dynamic command registration in Bladekit. It encapsulates the functionality required to register base commands and optionally additional commands from a development namespace, maintaining a modular approach to command management.



#### Purpose

The primary purpose of the `Devinci\Bladekit\Services` namespace is to encapsulate and modularize the functionalities performed by the BladekitServiceProvider. By organizing tasks into discrete components, Bladekit promotes code reusability, extensibility, and maintainability, facilitating a seamless integration experience for developers.

#### Focus Areas

1. **Dynamic Command Registration**: Bladekit focuses on providing a robust mechanism for dynamically registering commands within Laravel applications. The `BladekitCommandRegistrar` class encapsulates this functionality, allowing for the flexible addition of commands based on provided namespaces.


#### Usage

Developers can leverage the functionalities provided within this namespace to streamline command registration processes, manage Blade templates efficiently, and enhance the overall development experience within Laravel applications. Each component is designed to be modular and interoperable, promoting code organization and readability.

#### Get Started

To explore the capabilities of Bladekit within the `Devinci\Bladekit\Services` namespace, delve into the individual components listed above. Detailed documentation, usage examples, and references are available to assist you in integrating Bladekit seamlessly into your Laravel projects.

#### Contributions

Bladekit welcomes contributions from the developer community to enhance its features, improve documentation, and address issues. By contributing to Bladekit, you become part of a vibrant ecosystem dedicated to advancing Laravel development practices and empowering developers worldwide.

#### Connect with Us

For questions, support, or collaboration opportunities, reach out to the Bladekit team via email or join our community forums. We're here to support you in leveraging Bladekit's capabilities to build robust and innovative solutions within your Laravel projects.



***


# BladekitCommandRegistrar
## `Devinci\Bladekit\BladekitCommandRegistrar`

The `BladekitCommandRegistrar` class is part of the `Devinci\Bladekit\Services` namespace and is responsible for dynamically registering Bladekit commands based on provided namespaces. It offers functionality to manage the registration of base commands and additional commands from a development namespace, depending on whether development mode is enabled.

#### Overview

- **Namespace:** `Devinci\Bladekit\Services`
- **File Location:** [BladekitCommandRegistrar.php](link_to_file)
- **Extends:** None
- **Implements:** None

#### Properties

- `$commandClasses`: An array containing registered command classes.
- `$devMode`: Indicates whether development mode is enabled.
- `$devCommandClasses`: An array containing additional command classes specific to development mode.

#### Constructor

- **`__construct($devMode)`**: Initializes a new instance of the `BladekitCommandRegistrar` class.
  - Parameters:
    - `$devMode`: A boolean indicating whether development mode is enabled.

#### Methods

- **`initializeCommandClasses()`**: Initializes the command classes based on provided namespaces.
- **`getCommandClasses()`**: Retrieves the registered command classes.
- **`isDevModeEnabled()`**: Checks if development mode is enabled.
- **`getCommandsFromNamespace(string $namespace): array`**: Retrieves command classes from a specified namespace.

#### Public Methods

- **`getCommandClasses(): array`**: Retrieves the registered command classes. If development mode is enabled, additional commands from the development namespace are included.

#### Protected Methods

- **`isDevModeEnabled(): bool`**: Checks if development mode is enabled.
- **`getCommandsFromNamespace(string $namespace): array`**: Retrieves command classes from a specified namespace.

#### Usage

To use the `BladekitCommandRegistrar`, simply instantiate the class with the appropriate parameters. The registered command classes can then be retrieved using the `getCommandClasses()` method.

```php
use Devinci\Bladekit\Services\BladekitCommandRegistrar;

// Instantiate BladekitCommandRegistrar
$bladekitRegistrar = new BladekitCommandRegistrar(true); // Enable dev mode

// Retrieve registered command classes
$commandClasses = $bladekitRegistrar->getCommandClasses();
```

#### Example

```php
use Illuminate\Console\Command;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;

class MyCustomCommand extends Command
{
    // Custom command implementation
}

$bladekitRegistrar = new BladekitCommandRegistrar(true);

// Retrieve registered command classes
$commandClasses = $bladekitRegistrar->getCommandClasses();

// Output registered command classes
print_r($commandClasses);
```

This would output an array containing registered command classes, including additional commands from the development namespace if development mode is enabled.

***

# BladekitAssetRegistrar

## `Devinci\Bladekit\BladekitAssetRegistrar`


The `BladekitAssetRegistrar` class, located within the `Devinci\Bladekit\Services` namespace, is responsible for managing the registration and removal of Bladekit assets in Laravel applications. This class offers methods to initialize asset paths, prompt for confirmation before executing actions, modify directory permissions, retrieve asset paths, add new assets, and remove published assets.

#### Overview

- **Namespace:** `Devinci\Bladekit\Services`
- **File Location:** [BladekitAssetRegistrar.php](link_to_file)
- **Dependencies:** Symfony Console Component, Laravel File System Component

#### Core Functionalities

1. **Asset Initialization**: Initialize Bladekit assets by defining their paths.
2. **Confirmation Prompting**: Prompt the user for confirmation before executing certain actions.
3. **Directory Permission Modification**: Modify the permissions of specified directories.
4. **Asset Management**: Retrieve asset paths, add new assets, and remove published assets.

#### Methods

- **`initializeAssets()`:** Initializes the Bladekit assets by defining their paths.
- **`promptConfirmation(string $message, callable $callback)`:** Prompts the user for confirmation with a given message and executes the provided callback function if the user responds with "yes".
- **`modifyDirectoryPermissions(string $directory, int $permissions)`:** Modifies the permissions of the specified directory to the provided permissions.
- **`getAssets(): array`:** Retrieves the paths of the Bladekit assets.
- **`addAsset(string $tag, array $paths)`:** Adds a new asset path to the Bladekit assets.
- **`removeAsset(string $tag)`:** Removes published assets associated with the specified tag.

#### Usage

To utilize the functionalities provided by the `BladekitAssetRegistrar`, simply call the appropriate methods as needed within your Laravel application. You can initialize assets, retrieve asset paths, add new assets, and remove published assets seamlessly.

```php
use Devinci\Bladekit\Services\BladekitAssetRegistrar;

// Initialize assets
BladekitAssetRegistrar::initializeAssets();

// Retrieve asset paths
$assets = BladekitAssetRegistrar::getAssets();

// Add new asset
BladekitAssetRegistrar::addAsset('my-assets', [
    '/path/to/source' => '/path/to/destination',
]);

// Remove published asset
BladekitAssetRegistrar::removeAsset('my-assets');
```

#### Example

```php
use Devinci\Bladekit\Services\BladekitAssetRegistrar;

// Prompt for confirmation
BladekitAssetRegistrar::promptConfirmation('Are you sure you want to delete this asset?', function () {
    // Delete asset if confirmed
    BladekitAssetRegistrar::removeAsset('my-assets');
});
```

#### References

- [Symfony Console Component Documentation](link_to_symfony_console)
- [Laravel File System Component Documentation](link_to_laravel_file_system)

The `BladekitAssetRegistrar` class plays a crucial role in managing Bladekit assets within Laravel applications, ensuring efficient asset registration and removal processes.
