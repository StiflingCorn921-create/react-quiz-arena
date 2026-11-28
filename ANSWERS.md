# React Quiz Arena: Answers

Name: Josiah Angeles
GitHub username: StiflingCorn921-create

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React StrictMode runs useEffect twice in development. Actually: 2 requests for questions.json appeared in the Network tab.
P2: B, because if question.json does not exist, either res.ok is false or res.json() fails to parse the fallback HTML, so catch(err) runs and sets status to 'error'. Actually: The page showed "Could not load the questions." because Vite returned HTML (or a non-JSON response), causing res.json() to throw and trigger the catch block.
P3: C, because quizReducer throws an Error in the default case for unknown action 'strat', which crashes rendering. Actually: The page went blank and the Console showed "Uncaught Error: Unknown action: strat".
P4: A, because "A string of HTML" (index 0) is wrong (the correct answer is index 1), so points stay at 0 and optionClass highlights the selected option red, the correct option green, and fades the other two. Actually: 0 / 120 points showed, my option turned red, the right one turned green, and the other two faded.
P5: B, because dispatch queues a re-render rather than updating the DOM immediately, so nextRef.current is still null during the click handler and throws an error. Actually: Next appeared (from the queued re-render/effect) but was not focused by the click handler, and the Console showed a TypeError about reading 'focus' of null.
P6: B, because when status changes to 'finished', App stops rendering <Timer>, so React unmounts it and runs the useEffect cleanup function (clearInterval(id)). Actually: The interval stopped as soon as the finish screen appeared.
P7: B, because React StrictMode runs the effect twice in development; without the cleanup function, the first interval is never cleared, so two intervals run every second. Actually: 2 seconds disappeared for every real second.
P8: B, because each call to useLocalStorage creates its own independent useState hook, so updating one writes to localStorage but does not update the other component's state. Actually: The other component still showed the old list until it remounted or the page refreshed.
P9: C, because typing "Ana" triggers 3 state updates in FinishScreen (re-rendering Leaderboard 3 times), and React StrictMode renders twice in development (3 x 2 = 6). Actually: "sorting" was logged 6 times in the Console.
P10: B, because outside <SettingsContext>, useContext(SettingsContext) returns the default value null, so destructuring difficulty throws a TypeError. Actually: The page went blank and the Console showed an error about reading 'difficulty' of null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: Saw a blank page and "Too many re-renders" in the Console. It happened because onClick={giveBonus()} called giveBonus() immediately during render instead of passing the function, which called setXp() in an infinite render loop. Fixed by changing it to onClick={giveBonus}.
Bug 2: Typing a single letter in the name box caused it to lose focus. It happened because NameField was defined inside PlayerCard, so every state update created a new component type and React unmounted and remounted the input on every keystroke. Fixed by moving NameField outside PlayerCard and passing name and onChange as props.
Bug 3: Clicking "Bonus +5 XP" only added 1 XP instead of 5. It happened because state in a render is a snapshot, so calling setXp(xp + 1) five times in a loop queued the same value (xp + 1) five times. Fixed by using an updater function: setXp((x) => x + 1).
Bug 4: Clicking "Earn a badge" did not show the new badge immediately; it only appeared later on another render. It happened because badges.push() mutated the existing array in place and setBadges(badges) passed the same array reference, so React skipped re-rendering. Fixed by creating a new array: setBadges([...badges, 'Badge ' + (badges.length + 1)]).
Bug 5: A lone "0" appeared under the buttons before any badge was earned. It happened because when badges is empty, badges.length is 0, so {badges.length && (...)} evaluates to 0 and React renders the number 0. Fixed by changing the condition to {badges.length > 0 && (...)}.

