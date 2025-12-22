##Diceware Generator (Rust)
A fast, secure, and lightweight Diceware password generator written in Rust. This tool simulates the physical process of rolling five six-sided dice to select words from the standard Diceware wordlist ($6^5 = 7776$ total possibilities).

#Features:
- Cryptographically Secure: Uses rand::rng() (linked to the OS entropy source) to ensure high-quality randomness.
- Input Validation: Robust error handling for word counts and non-integer inputs.
- True Simulation: Mimics the physical Diceware process using a base-6 index calculation (Horner's Method).
- Cross-Platform: Available as a standalone binary for Linux and Windows.

#Download & Installation
Visit the Releases page to download the latest binary for your system.

#How to Use
1. Open your terminal or command prompt.
2. Navigate to the folder where you downloaded the file.
3. (Linux Only) Make the program exectuable: chmod +x diceware-linux
4. 
