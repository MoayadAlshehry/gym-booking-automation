# Gym Booking Automation

## Description
An automated Selenium script that navigates a gym booking portal to automatically secure class reservations. It logs in, identifies available classes for specific days and times, and books them or joins the waitlist if full.

## Features
- Automated login process.
- Intelligent scheduling: Targets specific class times (e.g., Tuesday/Thursday at 6:00 PM).
- Dynamic booking: Books the class or joins the waitlist depending on availability.
- Verification system: Checks the 'My Bookings' page to confirm success.
- Secure credential management via .env.

## Technologies
- Python 3.x
- selenium for browser automation and interaction.


## Installation
1. Clone the repository:
   `ash
   git clone https://github.com/yourusername/gym-booking-automation.git
   cd gym-booking-automation
   `
2. Install dependencies:
   `ash
   pip install -r requirements.txt
   `
3. Open main.py and replace the placeholder variables (YOUR_EMAIL_HERE, YOUR_PASSWORD_HERE) with your actual gym account credentials.

## Usage
Run the script to automatically navigate and book your classes:
`ash
python main.py
`

## Project Structure
- main.py: The main automation script.
- .env: Environment variables configuration.

## Requirements
- Python 3.9+
- Google Chrome Browser installed on your system.

## Future Improvements
- Headless browser execution for running on a remote server.
- Support for dynamically selecting class times via command-line arguments.
- Email/Discord notifications upon successful booking.

## License
This project is licensed under the MIT License.