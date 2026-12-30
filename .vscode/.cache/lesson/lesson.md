# Lesson: 8: Age Group Checker

Cheat concern: medium

## Estimated time

~35 minutes

## Goal

Write a C# method that takes an age and returns the age group, and test it with several ages.

## Concepts

if / else if / else with ranges, comparison operators, a method with a number parameter, return values, and choosing good test values.

## Instructions (step by step)

Lesson: Age Group Checker. The student writes a C# method that takes an age and returns the age group, and test it with several ages.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Plan the groups. Have the student say the three groups in plain words first: 12 or younger, 13 to 19, everyone else. Ask which ages sit at the edges. This is the third method of this kind, so let the student do more alone than in assignments 5 to 7.
3. The method. The student writes CategorizeAge with one number parameter. It returns "Child", "Teen" or "Adult". Checking the teen range with one comparison or with two joined by && is both fine.
4. Testing from Main. The student calls the method with at least four fixed ages and prints each age with its group.
5. Better tests. Ask which ages would catch a mistake with <= or <. Have the student try 12, 13, 19 and 20.
6. Explain it. Ask the student, in their own words, how they chose the test ages, and what a wrong comparison would have shown.

Common mistakes: < where <= is needed so 12 becomes a teen, separate ifs where else if is needed, a missing else, returning a word that is spelled differently from the assignment, printing in the method when it should return.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Choose test ages that could prove the method wrong, not only ages that are easy to get right. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Check the age ranges**
   Student must show: The code uses if, else if and else so that every age lands in exactly one group.
3. **Return the age group**
   Student must show: CategorizeAge takes a number as its parameter and returns the group as text for every age.
4. **Test four ages**
   Student must show: Main calls CategorizeAge with at least four fixed ages that together reach all three groups, and shows each age with its group.
5. **Test the edges**
   Student must show: The student ran the ages at the edges of the groups and the results are right.
6. **Explain it**
   Student must show: The student explains in their own words how they chose the test ages, and what a wrong comparison would have shown.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Two checks joined with && (and)

```csharp
int hour = 10;
if (hour >= 8 && hour < 17)
    Console.WriteLine("The desk is open");
else
    Console.WriteLine("The desk is closed");
```

### A method that returns a value

```csharp
static int YearsUntil(int fromYear, int toYear)
{
    return toYear - fromYear;
}
```

### Several tests in a row

```csharp
Console.WriteLine("2027 to 2030: " + YearsUntil(2027, 2030));
Console.WriteLine("2027 to 2027: " + YearsUntil(2027, 2027));
```

### Three outcomes

```csharp
int stock = 0;
if (stock == 0)
    Console.WriteLine("Sold out");
else if (stock < 5)
    Console.WriteLine("Almost gone");
else
    Console.WriteLine("In stock");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
