# Bit Stuffing and De-stuffing

FLAG = "01111110"


def bit_stuff(data):
    stuffed_data = ""
    count = 0

    for bit in data:
        if bit not in "01":
            raise ValueError("Input must contain only 0 and 1.")

        stuffed_data += bit

        if bit == '1':
            count += 1

            # Insert a 0 after five consecutive 1s
            if count == 5:
                stuffed_data += '0'
                count = 0
        else:
            count = 0

    return stuffed_data


def bit_destuff(data):
    original_data = ""
    count = 0
    i = 0

    while i < len(data):
        bit = data[i]

        if bit not in "01":
            raise ValueError("Frame data must contain only 0 and 1.")

        original_data += bit

        if bit == '1':
            count += 1

            if count == 5:
                # A stuffed 0 must follow five consecutive 1s
                i += 1

                if i >= len(data) or data[i] != '0':
                    raise ValueError("Invalid stuffed data.")

                count = 0
        else:
            count = 0

        i += 1

    return original_data


print("BIT STUFFING")
print("----------------------------------------")

data = input("Enter binary data: ")

try:
    # Sender performs bit stuffing
    stuffed_data = bit_stuff(data)

    # Add frame flags
    transmitted_frame = FLAG + stuffed_data + FLAG

    print("\nOriginal Data       :", data)
    print("Stuffed Data        :", stuffed_data)
    print("Transmitted Frame   :", transmitted_frame)

    # Receiver removes frame flags and de-stuffs data
    received_stuffed_data = transmitted_frame[len(FLAG):-len(FLAG)]
    received_data = bit_destuff(received_stuffed_data)

    print("De-stuffed Data     :", received_data)

    if received_data == data:
        print("\nTransmission successful: Original data recovered.")
    else:
        print("\nTransmission error: Data mismatch.")

except ValueError as error:
    print("Error:", error)
