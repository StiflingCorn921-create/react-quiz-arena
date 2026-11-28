# React Quiz Arena: Answers

Name: Josiah Angeles
GitHub username: StiflingCorn921-create

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React StrictMode runs useEffect twice in development. Actually: 2 requests for questions.json appeared in the Network tab.
P2: B, because if question.json does not exist, either res.ok is false or res.json() fails to parse the fallback HTML, so catch(err) runs and sets status to 'error'. Actually: The page showed "Could not load the questions." because Vite returned HTML (or a non-JSON response), causing res.json() to throw and trigger the catch block.
P3: A. Nothing happens, B. The first question shows, C. The page goes blank and the Console shows an error, D. The start card stays, with a red message
P4: A, because "A string of HTML" (index 0) is wrong (the correct answer is index 1), so points stay at 0 and optionClass highlights the selected option red, the correct option green, and fades the other two. Actually: 0 / 120 points showed, my option turned red, the right one turned green, and the other two faded.
P5:
P6:
P7:
P8:
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:

