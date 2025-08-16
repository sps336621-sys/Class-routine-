# Class-routine-
# Class Routine Dictionary
routine = {
    "Sunday": [
        "Physics (SCA)",
        "Math (SB)",
        "Computer (DK)",
        "Nepali (PS)",
        "Chemistry (SJ)",
        "Chemistry (SJ)",
        "P.E (SJ, LCM)"
    ],
    "Monday": [
        "Physics (SCA)",
        "Math (SB)",
        "Computer (DK)",
        "Nepali (PS)",
        "Chemistry (SJ)",
        "Chemistry (SJ)",
        "P.E (SJ, LCM)"
    ],
    "Tuesday": [
        "Chemistry (KP)",
        "Physics (ERP)",
        "English (RA)",
        "Math (SS)",
        "Nepali (SS)",
        "Math (ATM)",
        "Computer (DK)"
    ],
    "Wednesday": [
        "Chemistry (KP)",
        "Physics (ERP)",
        "English (RA)",
        "Math (SS)",
        "Nepali (SS)",
        "Math (ATM)",
        "Computer (DK)"
    ],
    "Thursday": [
        "Physics (FP)",
        "Chemistry (RBM)",
        "Math (SB)",
        "Maths (SS)",
        "English (VRS)",
        "Computer (DK)",
        "English (VRS)"
    ],
    "Friday": [
        "Chemistry (RBM)",
        "Physics (RO)",
        "Math (SJ)",
        "Maths (SS)",
        "English (VRS)",
        "Computer (DK)",
        "ECA"
    ]
}

# Function to get routine
def get_routine(day):
    day = day.capitalize()
    if day in routine:
        print(f"📅 Routine for {day}:")
        for i, subject in enumerate(routine[day], start=1):
            print(f"{i}. {subject}")
    else:
        print("❌ Invalid day! Please enter a valid weekday (Sunday-Friday).")


# Example usage
get_routine("Tuesday")
