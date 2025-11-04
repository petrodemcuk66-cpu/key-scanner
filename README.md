# 🔍 Key Scanner (C++)

This project is a **C++ tool** that scans files and folders for cryptographic keys using regular expressions and filesystem traversal.

## 🧠 Features
- Recursively scans folders using `std::filesystem`
- Detects PEM, RSA, and AWS keys via `std::regex`
- Displays file name, line number, and preview of match

## ⚙️ Compilation
```bash
g++ -std=c++17 -O2 scan_keys.cpp -o keyscanner
