# Character / Byte Stuffing and De-stuffing

FLAG = '~'
ESC = '}'

def stuff(data):
    stuffed_data = ""

    for char in data:
        # Escape the flag and escape characters in the data
        if char == FLAG or char == ESC:
            stuffed_data += ESC

        stuffed_data += char

    # Add frame delimiters
    return FLAG + stuffed_data + FLAG


def destuff(frame):
    # Check frame boundaries
    if len(frame) < 2 or frame[0] != FLAG or frame[-1] != FLAG:
        raise ValueError("Invalid frame: missing flag delimiters")

    data = frame[1:-1]
    original_data = ""
    i = 0

    while i < len(data):
        if data[i] == ESC:
            i += 1

            if i >= len(data):
                raise ValueError("Invalid frame: incomplete escape sequence")

        original_data += data[i]
        i += 1

    return original_data


print("CHARACTER / BYTE STUFFING")
print("----------------------------------------")

message = input("Enter the data to be transmitted: ")

# Sender performs stuffing
transmitted_frame = stuff(message)

print("\nOriginal Data       :", message)
print("Stuffed Frame       :", transmitted_frame)

# Receiver performs de-stuffing
received_data = destuff(transmitted_frame)

print("De-stuffed Data     :", received_data)

if received_data == message:
    print("\nTransmission successful: Original data recovered.")
else:
    print("\nTransmission error: Data mismatch.")
