# Registry Office System in C++

English | [Português](README.pt-BR.md)

Beginner academic project that simulates a registry office in the terminal. I built it to practise input and output, conditionals, loops, functions and file handling.

## Features

- Administrator login screen
- Interactive terminal menu
- Register a user (CPF, the Brazilian taxpayer number, plus first name, last name and role)
- Look up a user by CPF
- Delete a user by CPF

Each record is saved as a local text file named after the CPF. Updating records is not implemented.

## Technologies

- C++ with C-style input, output and file functions
- Structured programming
- Git and GitHub

## Running the project

The program uses the Windows console commands `cls` and `pause`, so it is meant for Windows. You need a C++ compiler such as MinGW-w64 or the one in Visual Studio.

```bash
g++ projeto_cartorio_versao_final.cpp -o sistema_cartorio
.\sistema_cartorio.exe
```

Use invented data only.

## Repository structure

```text
.
├── projeto_cartorio_versao_final.cpp        # Final version
├── Projeto_Cartorio_da_EBAC_versao_teste.cpp # Test version
├── Projeto_Cartorio_da_EBAC_versao_teste.exe
├── README.md
└── README.pt-BR.md
```

## Known limitations

- The login does not check the password correctly and must not be treated as security.
- Input lengths are not validated.
- Records are stored as unencrypted text.
- The menu and code comments are in Portuguese.

## Next improvements

- Fix the login and validate all input
- Split the code into header and implementation files
- Replace simple structures with classes
- Add automated tests
- Build a graphical interface or an API for a web version

## Author

Diego Vitor Lopes Gonçalves Souza, Software Engineering student at UNDB

[GitHub](https://github.com/diegovitor90)
