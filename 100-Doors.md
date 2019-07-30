<h1>Old code and samples to work through 100 doors</h1>
<h2>Sample Code</h2>
``doors = ['open', 'Closed', 'Open', 'Closed']`
`i = 0`
`x = 1`
`doors = ['Open' if doors[book] == 'Closed' else doors[book] for book in range(i, len(doors), x)]`
`print(doors)``

<h2>Process Flow</h2>
`#Go through doors and open every second door
print(doors)
#This code works for the increments we need. Need to make '2' and '3' variables that into the for loop
for book in range(2, len(doors), 3):
    if doors[book] == 'Open':
        doors[book] = 'Closed'`
`#Could turn this into a function???
for book in range(i, len(doors), i):
    if doors[book] == 'Closed':
        doors[book] = 'Open'
    print(doors[book])
#List comprehension of the above:
doors = ['Open' for book in range(i, len(doors), i) if doors[book] == 'Closed']`

<h2>Old and broken code</h2>
`#Old and broken code:
i = 1
while i < 4:
    print(i)
    for x in doors:
        if x == 'Closed':
            x = 'Open'
    i += 2
print(doors)
`