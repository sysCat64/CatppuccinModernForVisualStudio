# Catppuccin Modern for Visual Studio (Unofficial)

An **unofficial Catppuccin-based theme extension for Visual Studio 2026**.

> [!IMPORTANT]
> **Project status: No longer actively maintained**
>
> As of December 15, 2026 (JST), this extension is no longer available on the Visual Studio Marketplace.
> The source code and existing [GitHub Releases](https://github.com/sysCat64/CatppuccinModernForVisualStudio/releases) will remain available for historical reference.
>
> The maintainer no longer uses Visual Studio 2026, and no further updates or active support are planned.
> Compatibility with future Visual Studio updates is not guaranteed.
>
> For ongoing development, please refer to the official [Catppuccin for Visual Studio](https://github.com/catppuccin/visual-studio) project.
> For context regarding the Marketplace removal, see [Issue #1](https://github.com/sysCat64/CatppuccinModernForVisualStudio/issues/1).
>
> Thank you to everyone who has used this theme!

This theme was created primarily for personal use,  
with support for the Visual Studio 2026 theme extension system.

<p align="center">
   <a href="LICENSE.txt"><img src="https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=MIT&logoColor=d9e0ee&colorA=363a4f&colorB=b7bdf8"/></a>
</p>

---

## Overview

This extension brings the well-known  
[Catppuccin](https://catppuccin.com/) pastel color palette to Visual Studio 2026.

- Compatible with Visual Studio 2026
- Designed with respect for Catppuccin’s color philosophy
- Falls back to the Visual Studio default theme for undefined tokens

### Preview

#### Latte

<img src="./images/CatppuccinLatte.png" />

#### Frappé

<img src="./images/CatppuccinFrappe.png" />

#### Macchiato

<img src="./images/CatppuccinMacchiato.png" />

#### Mocha

<img src="./images/CatppuccinMocha.png" />

---

## Background

When this project was created, the official [Catppuccin for Visual Studio](https://github.com/catppuccin/visual-studio) theme was not yet compatible with Visual Studio 2026.

Therefore, this theme was created:

- For use in my own development environment
- To better understand the Visual Studio 2026 theme extension specification

This repository is an **unofficial derivative project**  
and is not directly affiliated with the official Catppuccin project.

---

## Features

- Color scheme based on the Catppuccin palette
- Supports the new theme definition model introduced in Visual Studio 2026
- Primarily defines Editor, Text, and core UI tokens
- Undefined UI elements fall back to the Visual Studio default theme
- Simple structure intended for personal use

---

## Originally Supported Environment

- Visual Studio 2026
- Windows 10 / Windows 11

---

## Installation

The Marketplace listing has been removed. The existing release is provided as-is, without active maintenance.

### Option 1: Install via VSIX

1. Download the `.vsix` file from [GitHub Releases](https://github.com/sysCat64/CatppuccinModernForVisualStudio/releases)
2. Double-click the file to install
3. Restart Visual Studio
4. Navigate to  
   `Tools` → `Options` → `Environment` → `General` → `Color theme`  
   and select this theme

### Option 2: Build from Source (For Developers)

```bash
git clone https://github.com/sysCat64/CatppuccinModernForVisualStudio.git
```
