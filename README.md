# ph_levels.py

ph = int(input('Enter a pH value(0-14): '))

if 0 <= ph <= 14:
    if ph > 7:
        print("Basic")
    elif ph < 7:
        print("Acidic")
    else:
        print("Neutral")
else:
    print("Please enter a value between 0 and 14.")
