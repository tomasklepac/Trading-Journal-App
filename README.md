# 📈 Trading Journal App

**TradingJournalApp** is a modern mobile application built with **.NET MAUI** that allows traders to record their trades, track statistics, and analyze account performance using clear and interactive charts.


<p align="center">
  <img src="https://github.com/user-attachments/assets/a52cde5c-98b7-404d-9322-fc5edcda1fc4" width="350" alt="Journal Screen">
  &nbsp;&nbsp;&nbsp;
  <img src="https://github.com/user-attachments/assets/6a4687f6-543a-4010-80be-ac88a425ad74" width="350" alt="Analytics Screen">
</p>



## ✨ Features

- ✅ **Trade Recording** – via a clean and intuitive form with options for direction, confluence, result, and more.  
- 📅 **Trading Day Overview** – a daily summary showing total PnL and the number of trades.  
- 📊 **Analytics Section** – win rate, average profit/loss, Long vs. Short ratio, and account growth over time.  
- 🔍 **Time Range Filtering** – current month, year, or custom date range.  
- 💡 **Trade Editing and Deletion** – easily modify or remove trades using popup windows.  
- 🌙 **Dark Mode** – modern UI with a dark theme and contrasting elements.

## 📱 Technologies Used

- [.NET MAUI](https://learn.microsoft.com/dotnet/maui/) – cross-platform development for Android/iOS  
- **SQLite** – local trade storage  
- **MVVM** – architecture separating business logic from UI  
- **LiveChartsCore** – data visualization and PnL performance charts

## 🏁 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/username/TradingJournalApp.git
   cd TradingJournalApp
   ```

2. Open the project in **Visual Studio 2022+** with the **.NET MAUI workload** installed.

3. Build and run the app on an Android/iOS emulator or a real device.

## 📂 Project Structure

```
TradingJournalApp/
│
├── Views/                  # .xaml files for each screen (Journal, Analytics, Popups)
├── ViewModels/             # MVVM logic for data presentation and event handling
├── Models/                 # Data models such as Trade, TradeDay, etc.
├── Data/                   # SQLite repository (TradeRepository.cs)
├── Resources/              # Styles, colors, fonts
├── App.xaml                # Global app styling
└── MainPage.xaml           # Navigation tabs
```

## 🛠 TODO

- CSV export  
- Cloud sync (e.g., Firebase)  
- Advanced filtering (by instrument, result, etc.)

## 👨‍💻 Author

**Tomáš Klepač**  
Faculty of Applied Sciences, University of West Bohemia (ZČU)
