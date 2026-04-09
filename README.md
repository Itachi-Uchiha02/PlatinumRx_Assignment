# PlatinumRx_Assignment


##Python

###01 Time Convertor

def convert(minutes):
    return f"{minutes//60} hrs {minutes%60} minutes"

print(convert(200))
print(convert(60))


###02 Remove Duplicates

def remove_dup(s):
    res=""
    for c in s:
        if c not in res:
            res+=c
    return res

print(remove_dup("qwwerty"))



#SQL


#Last booked room

SELECT user_id, room_no
FROM bookings
ORDER BY booking_date DESC
LIMIT 1;

#Billing calculation

SELECT b.booking_id,
       SUM(bc.item_quantity * i.item_rate) AS total_bill
FROM bookings b
JOIN booking_commercials bc ON b.booking_id = bc.booking_id
JOIN items i ON bc.item_id = i.item_id
GROUP BY b.booking_id;

#Bills > 1000

SELECT b.booking_id,
       SUM(bc.item_quantity * i.item_rate) AS total_bill
FROM bookings b
JOIN booking_commercials bc ON b.booking_id = bc.booking_id
JOIN items i ON bc.item_id = i.item_id
GROUP BY b.booking_id
HAVING total_bill > 1000;

#2nd Highest Bill

SELECT total_bill
FROM (
    SELECT SUM(bc.item_quantity * i.item_rate) AS total_bill
    FROM bookings b
    JOIN booking_commercials bc ON b.booking_id = bc.booking_id
    JOIN items i ON bc.item_id = i.item_id
    GROUP BY b.booking_id
) t
ORDER BY total_bill DESC
LIMIT 1 OFFSET 1;





##SpreadSheet Link


https://docs.google.com/spreadsheets/d/11Q4BBHGQnQGWUNaDk6wWBGCVLdyG0KfP_3cgR9fAnak/edit?usp=sharing
