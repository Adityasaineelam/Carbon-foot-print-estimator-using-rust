#  Carbon Footprint Tracker CLI (Rust)

This is a simple command-line tool written in Rust that calculates carbon emissions based on daily activities. It demonstrates core Rust concepts like structs, enums, ownership, borrowing, and external crates like `chrono` and `serde`.

##  Features

- Tracks activities like car travel, bus rides, food consumption, and fuel usage
- Calculates CO₂ emissions based on predefined multipliers
- Records each activity with date, category, amount, and emissions
- Displays a summary report with total emissions

##  Built With

- [Rust](https://www.rust-lang.org/)
- [chrono](https://crates.io/crates/chrono) — for date/time
- [serde](https://crates.io/crates/serde) — for serialization (optional)

## Installation

1. Install Rust:  
   https://www.rust-lang.org/tools/install

2. Clone this repository:

   ```bash
   git clone https://github.com/your-username/carbon-footprint-tracker
   cd carbon-footprint-tracker
