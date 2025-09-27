# Aim:
To design and implement workflows in UiPath using Repeat Number of Times, While, and Do While loops, in order to demonstrate different looping mechanisms that print counter values from 1 to 5. 
* Repeat Number of Times → executes activities a fixed number of times.
* While Loop → executes activities repeatedly while a condition is true (pre-condition check).
* Do While Loop → executes activities at least once and then continues while the condition is true (post-condition check).

# Procedure:
## Repeat Number of Times:
* Variables: counter (Int32, default = 1).
* Use Repeat Number of Times (NumberOfTimes = 5).
* Inside, add a Message Box → currentItem.ToString.


## Do While loop:
* Create a Sequence. Variables: counter (Int32).
* Drag Do While into the Sequence.
* Inside the Do body add: Log Message counter.ToString() and an Assign counter = counter + 1.
* Set the Do While Condition to counter <= 5.
* Save and Run — body runs first, then condition checked; repeats while condition is true.

## While Loop:
* Variable: counter (Int32).
* Use While activity with condition: counter <= 5.
* Inside While: Message Box → counter.ToString Assign → counter = counter + 1 Shows 5 message boxes, values 1–5.

# OUTPUT :

## Repeat Number of Times:
<img width="1919" height="1022" alt="Screenshot 2025-09-27 103459" src="https://github.com/user-attachments/assets/d37f71fa-c064-48ec-9cb4-826e13c190eb" />

## Do-While loop:
<img width="1918" height="1022" alt="Screenshot 2025-09-27 110325" src="https://github.com/user-attachments/assets/0ca0b57f-5406-4b1a-93be-a6955d2171c3" />


## While loop:
<img width="1919" height="1018" alt="Screenshot 2025-09-27 105301" src="https://github.com/user-attachments/assets/d3458cdc-9493-4ae6-9812-1c6843072b59" />

# Result:
The workflows were successfully executed: Using Repeat Number of Times, the loop iterated exactly 5 times and displayed counter values from 1 to 5. Using While loop, the workflow checked the condition before each iteration and displayed counter values from 1 to 5. Using Do While loop, the workflow executed the body once before checking the condition and then displayed counter values from 1 to 5.


