# GOLD Parser Templates

A curated collection of `.pgt` (Program Template) skeleton files for the **GOLD Parsing System**. These templates generate ready-to-use boilerplate code—including symbol enumerations, production rule constants, and reduction structures—directly from the **GOLD Parser Builder**.

## Overview

In the GOLD Parsing System workflow, the **Builder** compiles your grammar (`.grm`) into a binary Compiled Grammar Table (`.egt` or `.cgt`). To bridge that binary table with your application code, the Builder uses `.pgt` template files to output language-specific parser skeletons. 

This repository centralizes updated, clean, and community-maintained templates across multiple languages and GOLD engines.

## Repository Structure

```text
gold-parser-templates/
├── csharp/             # Templates for .NET / C# engines (GOLD Engine, Calitha)
├── cpp/                # C++ header and source skeleton templates
├── delphi/             # Object Pascal / Delphi templates
├── java/               # Java engine templates
├── javascript/         # JavaScript / TypeScript parser templates
├── python/             # Python parser templates
├── rust/               # Rust AST and reduction templates
├── CONTRIBUTING.md     # Guidelines for submitting new templates
└── LICENSE             # Repository license
```

## Available Templates

| Language | Target Engine / Library | File Name | Description |
| :--- | :--- | :--- | :--- |
| **C#** | GOLD Engine .NET | `CSharp-GoldEngine.pgt` | Generates strong-typed symbol/rule enums and a switch-case parser skeleton. |
| **C#** | Calitha Engine | `CSharp-Calitha.pgt` | Creates event-driven token and rule reduction handlers. |
| **C++** | GOLD C++ Engine | `CPP-Standard.pgt` | Generates header and source boilerplate with enum mappings. |
| **Delphi** | GOLD Delphi Engine | `Delphi-Engine.pgt` | Produces Object Pascal unit skeletons with symbol and rule constants. |
| **Java** | GOLD Java Engine | `Java-Engine.pgt` | Generates a Java class template with production constants and parser loop. |
| **Python** | PyGOLD | `Python-PyGOLD.pgt` | Creates a Pythonic dictionary/enum mapping and AST builder stub. |
| **Rust** | gold-parser-rs | `Rust-AST.pgt` | Builds strongly-typed Rust enums and match arms for reductions. |
| **TypeScript** | JS/TS GOLD Engine | `TypeScript-AST.pgt` | Outputs typed enums and reduction switch blocks for modern TS projects. |

## Installation & Usage

1. **Clone the repository** (or download the specific `.pgt` file you need):
   ```bash
   git clone https://github.com
   ```

2. **Copy templates to GOLD Parser Builder:**
   * Locate your GOLD Parser Builder installation directory (typically `C:\Program Files (x86)\GOLD Parser Builder\`).
   * Copy the `.pgt` files into the `Templates` subfolder.

3. **Generate skeleton code:**
   * Open your `.grm` grammar file in **GOLD Parser Builder**.
   * Compile the grammar (`Next` -> `Next` until the DFA and LALR tables are built).
   * On the **Create a Skeleton Program** step, select your template from the dropdown list.
   * Click **Create** and save the generated source file directly into your project.

## Writing & Customizing Templates

GOLD Parser templates use a tag-based macro syntax to iterate over your compiled grammar's metadata. To modify an existing template or build a new one:

* Wrap terminal and non-terminal definitions inside `##SYMBOLS` and `##END-SYMBOLS`.
* Wrap production rules inside `##RULES` and `##END-RULES`.
* Use built-in tags like `%Name%`, `%Value%`, and `%Description%` to inject grammar data.
* Consult the official [GOLD Parser Template Documentation](http://goldparser.org) for the full list of supported tags and formatting parameters.

## Contributing

Contributions are welcome! If you have built a template for a new language or modernized an existing one:

1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/add-go-template`).
3. Add your `.pgt` file to the corresponding language directory. Include a brief comment header inside the file specifying the target engine and version.
4. Update the **Available Templates** table in this `README.md`.
5. Open a Pull Request.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

*Disclaimer: GOLD Parser was created by Devin Cook. This repository is an independent, community-driven resource and is not officially affiliated with the original author.*
