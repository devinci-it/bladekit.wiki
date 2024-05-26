![logo](https://raw.githubusercontent.com/devinci-it/bladekit/main/icon.svg)

---

### Index

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Configuration](#configuration)
    - [Service Provider](#service-provider)
    - [Publishing Assets](#publishing-assets)
    - [Including Assets](#including-assets)
4. [Directory Structure](#directory-structure)
    - [CSS](#css)
    - [Fonts](#fonts)
    - [Icons](#icons)
    - [Images](#images)
    - [JavaScript](#javascript)
    - [SCSS](#scss)
    - [Views](#views)
5. [Components](#components)
    - [Multi-Input](#multi-input)
    - [Search Bar](#search-bar)
    - [Search Results](#search-results)
6. [Advanced Usage](#advanced-usage)
    - [Customizing Styles](#customizing-styles)
    - [Customizing Scripts](#customizing-scripts)
7. [FAQ](#faq)
8. [Troubleshooting](#troubleshooting)

---

## Introduction

Bladekit is a library that provides ready-to-use Blade components for Laravel applications, simplifying the process of building dynamic user interfaces.

---

## Installation

To install Bladekit, add the package to your Laravel project using Composer:

```bash
composer require devinci/bladekit
```

---

## Configuration

### Service Provider

The `BladekitServiceProvider` is automatically discovered by Laravel. However, if you need to register it manually, add the service provider to the `providers` array in your `config/app.php` file:

```php
'providers' => [
    // Other Service Providers

    Devinci\Bladekit\BladekitServiceProvider::class,
],
```

### Publishing Assets

To publish the package assets (views, CSS, JavaScript, etc.), run the following command:

```bash
php artisan vendor:publish --tag=bladekit-assets
```

This will publish the assets to the appropriate directories in your Laravel project.

### Including Assets

Include the necessary CSS and JavaScript assets in your Blade layout:

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- Other head elements -->
    @bladekitStyles
</head>
<body>
    <!-- Page content -->
    @bladekitScripts
</body>
</html>
```

---

## Directory Structure

Bladekit publishes its assets into specific directories within your Laravel project's `resources` and `public` folders. Here's an overview of the structure:

### CSS

```plaintext
resources/
├── css
│   ├── app.css
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               ├── app.css
│               ├── buttons.css
│               ├── form.css
│               ├── index.css
│               ├── margin.css
│               ├── margin.css.map
│               ├── padding.css
│               ├── padding.css.map
│               ├── reset.css
│               ├── sidebar.css
│               ├── styles.css
│               ├── table.css
│               └── typography.css
```

Bladekit provides a comprehensive set of CSS files for various purposes including buttons, forms, tables, and typography.

### Fonts

```plaintext
resources/
├── fonts
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               └── HubotSans[slnt,wdth,wght].woff2
```

Bladekit includes custom fonts that can be used throughout your application.

### Icons

```plaintext
resources/
├── icons
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               ├── all.svg
│               ├── cert.svg
│               ├── copy.svg
│               ├── date.svg
│               ├── del.svg
│               ├── delete.svg
│               ├── discover.svg
│               ├── edit.svg
│               ├── email.svg
│               ├── favorite.svg
│               ├── file.svg
│               ├── gist.svg
│               ├── git.svg
│               ├── home.svg
│               ├── id.svg
│               ├── issuer.svg
│               ├── link.svg
│               ├── lookup.svg
│               ├── name.svg
│               ├── net.svg
│               ├── new.svg
│               ├── password.svg
│               ├── plus.svg
│               ├── save.svg
│               ├── search.svg
│               ├── stop.svg
│               └── username.svg
```

A variety of SVG icons are included for use in your application interfaces.

### Images

```plaintext
resources/
├── images
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               ├── delete-icon.svg
│               ├── edit-icon.svg
│               ├── git.svg
│               ├── repo.svg
│               └── save-icon.svg
```

Bladekit also includes images that can be used within your components.

### JavaScript

```plaintext
resources/
├── js
│   ├── app.js
│   ├── bootstrap.js
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               ├── app.js
│               └── bootstrap.js
```

JavaScript files are provided to enhance the interactivity of your components.

### SCSS

```plaintext
resources/
├── scss
│   └── vendor
│       └── devinci-it
│           └── bladekit
│               ├── bg.css
│               ├── bg.css.map
│               ├── bg.scss
│               ├── border.css
│               ├── border.css.map
│               ├── border.scss
│               ├── layout.css
│               ├── layout.css.map
│               ├── layout.scss
│               ├── margin.css
│               ├── margin.css.map
│               ├── margin.scss
│               ├── padding.css
│               ├── padding.css.map
│               ├── padding.scss
│               ├── shadow.css
│               ├── shadow.css.map
│               └── shadow.scss
```

SCSS files are included for more advanced and customizable styling options.

### Views

```plaintext
resources/
├── views
│   ├── vendor
│       └── devinci-it
│           └── bladekit
│               ├── components
│               │   ├── action-menu-item.blade.php
│               │   ├── crud-table.blade.php
│               │   ├── empty-state.blade.php
│               │   ├── form
│               │   │   ├── file-upload.blade.php
│               │   │   ├── form-control.blade.php
│               │   │   ├── multi-input.blade.php
│               │   │   └── multi-step-form.blade.php
│               │   ├── layouts
│               │   │   ├── accordion.blade.php
│               │   │   ├── app.blade.php
│               │   │   └── grid.blade.php
│               │   ├── mods
│               │   │   ├── accordion-item.blade.php
│               │   │   ├── crud-table.blade.php
│               │   │   ├── info-card.blade.php
│               │   │   ├── item-groups.blade.php
│               │   │   ├── menu-dropdown.blade.php
│               │   │   ├── page-header.blade.php
│               │   │   └── tab-panel.blade.php
│               │   ├── search-bar.blade.php
│               │   ├── search-results.blade.php
│               │   ├── search.blade.php
│               │   └── shared
│               │       ├── card.blade.php
│               │       ├── dynamic-table.blade.php
│               │       ├── modal.blade.php
│               │       ├── search-results.blade.php
│               │       └── sublink-card.blade.php
│               ├── livewire
│               │   ├── crud-table.blade.php
│               │   ├── demo
│               │   │   ├── showcase.blade.php
│               │   │   └── tags-demo.blade.php
│               │   ├── search-bar.blade.php
│               │   └── search-component.blade.php
│               ├── partials
│               │   ├── footer.blade.php
│               │   ├── header.blade.php
│               │   └── navbar.blade.php
│               └── welcome.blade.php
```

Bladekit includes a variety of Blade view templates for different components and layouts.

---

## Components

### Multi-

Input

The `form.multi-input` component allows users to create dynamic input fields for adding categories or tags.

#### Usage

Include the `form.multi-input` component in your Blade view:

```blade
<x-bladekit::form.multi-input
    label="Categories"
    name="categories"
    placeholder="Enter a category"
    required
/>
```

#### Parameters

- `label` (required): The text label for the input field.
- `name` (required): The name attribute for the input field.
- `placeholder` (optional): The placeholder text for the input field.
- `required` (optional): Indicates whether the input field is required.

#### Example

```blade
<form method="POST" action="/submit-form">
    @csrf
    <x-bladekit::form.multi-input
        label="Categories"
        name="categories"
        placeholder="Enter a category"
        required
    />
    <button type="submit">Submit</button>
</form>
```

### Search Bar

The `search-bar` component is a Livewire component for implementing a search functionality.

#### Usage

Include the `search-bar` component in your Blade view:

```blade
<livewire:bladekit::search-bar />
```

### Search Results

The `search-results` component is used to display search results.

#### Usage

Include the `search-results` component in your Blade view:

```blade
<livewire:bladekit::search-results />
```

---

## Advanced Usage

### Customizing Styles

You can customize the styles of Bladekit components by modifying the CSS files published to your project.

### Customizing Scripts

You can customize the JavaScript functionality by modifying the JS files published to your project.

---

## FAQ

**Q:** How do I publish only specific assets?
**A:** Use the `--tag` option with the `vendor:publish` command to publish specific assets.

**Q:** Can I use Bladekit components without Livewire?
**A:** Some components may depend on Livewire. Check the documentation for specific component requirements.

---

## Troubleshooting

If you encounter issues with Bladekit, refer to the following steps:

1. Ensure you have published the assets.
2. Check for any console errors in your browser.
3. Verify the service provider is registered.
4. Consult the Laravel and Livewire documentation for additional troubleshooting tips.