# User Information App

A Streamlit web application that allows users to submit names and ages, storing them in a SQLite database and displaying all entries.

## Features

- Add new users with name and age
- Store data in SQLite database
- Display all current users in a table format
- Simple and intuitive web interface

## Installation

1. Clone the repository:
```bash
git clone <your-github-repo-url>
cd <repository-name>
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
streamlit run app.py
```

## Usage

1. Open your web browser and navigate to the URL shown in the terminal
2. Enter a name and age in the form
3. Click "Submit" to add the entry to the database
4. View all current entries in the table below

## Technologies Used

- **Streamlit**: Web application framework
- **SQLite**: Lightweight database
- **Pandas**: Data manipulation and display
- **Python**: Backend programming language

## Project Structure

```
├── app.py              # Main application file
├── requirements.txt    # Python dependencies
├── README.md          # Project documentation
└── .gitignore         # Git ignore rules
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).
