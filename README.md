# Diceware Generator (Rust)
A fast, secure, and lightweight Diceware password generator written in Rust. This tool simulates the physical process of rolling five six-sided dice to select words from the standard Diceware wordlist ($6^5 = 7776$ total possibilities).

## Features:
- Cryptographically Secure: Uses rand::rng() (linked to the OS entropy source) to ensure high-quality randomness.
- Input Validation: Robust error handling for word counts and non-integer inputs.
- True Simulation: Mimics the physical Diceware process using a base-6 index calculation (Horner's Method).
- Cross-Platform: Available as a standalone binary for Linux and Windows.

## Download & Installation
Visit the [Releases](https://github.com/JPRock54/Diceware-Rust/releases) page to download the latest binary for your system. Or build it yourself: [Building from Source](https://github.com/JPRock54/Diceware-Rust?tab=readme-ov-file#building-from-source).

## How to Use
1. Open your terminal or command prompt.
2. Navigate to the folder where you downloaded the file.
3. (Linux Only) Make the program exectuable: chmod +x Diceware-amd64-linux-v1.0.1 
4. Run the program:
    - Linux: ./Diceware-amd64-linux-v1.0.1 
    - Windows: Diceware-amd64-windows-v1.0.1.exe 

## Security Note
This program uses a modified Diceware wordlist found [here](https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt). For maximum security, it is recommended to use at least 6 words for your passphrase. This provides approximately 77 bits of entropy, which is currently considered secure against modern brute-force attacks.

## Building from Source
If you have Rust installed, you can build the project yourself:
```
git clone https://github.com/JPRock54/Diceware-Rust.git
cd Diceware-Rust
cargo build --release
```