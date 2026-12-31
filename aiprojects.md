---
layout: default
title: Adventures in AI
page_class: page-aiprojects
---

<div class="summary-block hire-box" markdown="0">
<p><strong>Want one built?</strong> I build tools like these with Claude, for small businesses, startups and educators. Email <a href="mailto:builder@hintwise.org?subject=Project%20idea%20(via%20aiprojects)">builder@hintwise.org</a> with a paragraph about the problem. Paid projects welcome, interesting ones may be done for free :-)</p>
<p><strong>My biggest project:</strong> <a href="#digital-student-assistant">Digital Student Assistant</a>, the AI teaching assistant my data structures students are using now. It asks before it tells and will not hand over homework solutions. Look around with the demo account <code>demo@hintwise.org</code> (no code needed).</p>
<p class="summary-links"><a href="https://github.com/pisanuw/claude-built-apps">87 apps and their code</a> <a href="https://studio.hintwise.org/">600+ ideas I could build for you</a></p>
</div>

<div class="intro-text">
My PhD (Northwestern, 1998) was in AI &mdash; qualitative reasoning and diagrammatic problem-solving, what is now called GOFAI. I built a system that solved 150 problems from a university-level thermodynamics textbook.

Today's AI is a different beast: statistical models, billions of parameters, and the ability to hold a conversation and write production code. I started building with Claude, Gemini, ChatGPT, and GitHub Copilot in March 2026. Everything below was built with significant AI assistance, in reverse chronological order.
</div>

<!-- =============================================================
     TABLE OF CONTENTS. Keep it in sync with the headings below.

     NOTE FOR CLAUDE, or any other agent editing this page: the list is
     split into topic groups, each an <h4 class="toc-group"> and a <ul>.
     The project descriptions below stay in plain newest-first order;
     only this list is grouped. When you add a project, put its <li> at
     the top of "Latest", which always holds the 7 newest projects, then
     move the oldest "Latest" entry into the topic group it fits best
     (other groups hold 3 to 10 entries; add or split a group if needed).
     Inside every group keep page order, newest first. Bump the number
     in the toc-count line. The href is the heading's kramdown anchor:
     the heading text lowercased, everything but letters, digits, spaces
     and hyphens dropped, then spaces turned into hyphens. So
     "### [Heap Arena Replay](url)" is reached by "#heap-arena-replay".
     Where a heading carries a description after the link, the list uses
     the link text alone, but the anchor still comes from the whole
     heading: "### [MeetMe](url) - Joint Meeting Finder" is
     "#meetme--joint-meeting-finder", two hyphens.
     ============================================================= -->
<nav class="project-toc" aria-label="Project index">
<p class="toc-count">121 projects, grouped by topic, newest first within each group</p>
<h4 class="toc-group">Latest</h4>
<ul>
  <li><a href="#nobody-said-that">Nobody Said That</a></li>
  <li><a href="#will-it-stop">Will It Stop?</a></li>
  <li><a href="#two-losing-games">Two Losing Games</a></li>
  <li><a href="#share-a-deck">Share-a-Deck</a></li>
  <li><a href="#worst-case-workshop">Worst Case Workshop</a></li>
  <li><a href="#tangle-to-untie">Tangle to Untie</a></li>
  <li><a href="#sorting-network-golf">Sorting Network Golf</a></li>
</ul>
<h4 class="toc-group">Small Business &amp; Nonprofit Tools</h4>
<ul>
  <li><a href="#delivery-canary">Delivery Canary</a></li>
  <li><a href="#qualified-overtime-checker">Qualified Overtime Checker</a></li>
  <li><a href="#us-duty-price-sheet">US Duty Price Sheet</a></li>
  <li><a href="#donation-receipts">Donation Receipts</a></li>
</ul>
<h4 class="toc-group">Systems &amp; Architecture</h4>
<ul>
  <li><a href="#gpu-parallel-puzzler">GPU Parallel Puzzler</a></li>
  <li><a href="#leap-second-lab">Leap Second Lab</a></li>
  <li><a href="#pull-the-pin">Pull the Pin</a></li>
  <li><a href="#lockstep-lab">Lockstep Lab</a></li>
  <li><a href="#cache-miss-theater">Cache Miss Theater</a></li>
  <li><a href="#fork-count">Fork Count</a></li>
  <li><a href="#program-alarm-1202">Program Alarm 1202</a></li>
  <li><a href="#heap-arena-replay">Heap Arena Replay</a></li>
  <li><a href="#sql-replay">SQL Replay</a></li>
</ul>
<h4 class="toc-group">Algorithms &amp; Reasoning</h4>
<ul>
  <li><a href="#stepwise">StepWise</a></li>
  <li><a href="#tiny-brains-league">Tiny Brains League</a></li>
  <li><a href="#data-structure-city">Data Structure City</a></li>
  <li><a href="#edit-graph-lab">Edit Graph Lab</a></li>
  <li><a href="#diagram-layout-engine">Diagram Layout Engine</a></li>
  <li><a href="#state-space-atlas">State Space Atlas</a></li>
  <li><a href="#elevator-algorithm-lab">Elevator Algorithm Lab</a></li>
  <li><a href="#type-witness">Type Witness</a></li>
  <li><a href="#pathfinding-playground">Pathfinding Playground</a></li>
  <li><a href="#ltms-a-truth-maintenance-system-in-python">LTMS: A Truth Maintenance System in Python</a></li>
  <li><a href="#tps---thermodynamics-problem-solver">TPS - Thermodynamics Problem Solver (offline)</a></li>
</ul>
<h4 class="toc-group">Games &amp; Puzzles</h4>
<ul>
  <li><a href="#term-puzzle-season">Term Puzzle Season</a></li>
  <li><a href="#bot-ladder">Bot Ladder</a></li>
  <li><a href="#tetromino-arcade">Tetromino Arcade</a></li>
  <li><a href="#outguess-me">Outguess Me</a></li>
  <li><a href="#reverse-minesweeper-studio">Reverse Minesweeper Studio</a></li>
  <li><a href="#ladder-games">Ladder Games</a></li>
  <li><a href="#mult-streak">Mult Streak</a></li>
  <li><a href="#letter-game">Letter Game</a></li>
  <li><a href="#40-greatest-innovations--ordering-game">40 Greatest Innovations – Ordering Game</a></li>
  <li><a href="#cloud-games-portal">Cloud Games Portal</a></li>
</ul>
<h4 class="toc-group">Codes, Ciphers &amp; Chess</h4>
<ul>
  <li><a href="#modulo-bias-microscope">Modulo Bias Microscope</a></li>
  <li><a href="#tamerlane-board">Tamerlane Board</a></li>
  <li><a href="#bombe-bench">Bombe Bench</a></li>
  <li><a href="#cipher-ladder">Cipher Ladder</a></li>
  <li><a href="#mychessmaster">MyChessMaster</a></li>
  <li><a href="#stockreptile---a-chess-playing-web-app-and-learning-tool">StockReptile</a></li>
</ul>
<h4 class="toc-group">Playful Experiments</h4>
<ul>
  <li><a href="#frank-verdict">Frank Verdict</a></li>
  <li><a href="#brick-by-constraint">Brick by Constraint</a></li>
  <li><a href="#poincar-paint">Poincaré Paint</a></li>
  <li><a href="#pluck-lab">Pluck Lab</a></li>
  <li><a href="#brocot-gear-finder">Brocot Gear Finder</a></li>
  <li><a href="#code-analogy-forge">Code Analogy Forge</a></li>
  <li><a href="#sound-sketchpad">Sound Sketchpad</a></li>
  <li><a href="#emoji-lingua">Emoji Lingua</a></li>
  <li><a href="#bullet-impact-simulator">Bullet Impact Simulator</a></li>
</ul>
<h4 class="toc-group">Developer Tools</h4>
<ul>
  <li><a href="#misrepresentation-preflight">Misrepresentation Preflight</a></li>
  <li><a href="#repo-weight-map">Repo Weight Map</a></li>
  <li><a href="#cron-cartographer">Cron Cartographer</a></li>
  <li><a href="#har-detective">HAR Detective</a></li>
  <li><a href="#code-review-gauntlet">Code Review Gauntlet</a></li>
  <li><a href="#ui-diff-lens">UI Diff Lens</a></li>
  <li><a href="#shortcut-sprint">Shortcut Sprint</a></li>
  <li><a href="#migration-diff-narrator">Migration Diff Narrator</a></li>
  <li><a href="#schema-storyteller">Schema Storyteller</a></li>
  <li><a href="#html-editor">HTML Editor</a></li>
</ul>
<h4 class="toc-group">Accessibility</h4>
<ul>
  <li><a href="#heard-as-check">Heard-As Check</a></li>
  <li><a href="#tagging-doctor">Tagging Doctor</a></li>
  <li><a href="#screen-reader-journeys">Screen Reader Journeys</a></li>
  <li><a href="#health-page-tracker-watch">Health Page Tracker Watch</a></li>
  <li><a href="#popup-check">Popup Check</a></li>
  <li><a href="#accessibility-fleet-log">Accessibility Fleet Log</a></li>
  <li><a href="#acr-draft">ACR Draft</a></li>
  <li><a href="#consent-leak-watch">Consent Leak Watch</a></li>
  <li><a href="#game-palette-inspector">Game Palette Inspector</a></li>
  <li><a href="#accessibility-lens">Accessibility Lens</a></li>
  <li><a href="#canvas-accessibility-fixer">Canvas Accessibility Fixer (offline)</a></li>
</ul>
<h4 class="toc-group">Working with LLMs &amp; Agents</h4>
<ul>
  <li><a href="#let-me-claude-that">Let Me Claude That</a></li>
  <li><a href="#agent-blast-radius">Agent Blast Radius</a></li>
  <li><a href="#prompt-shrink-ray">Prompt Shrink Ray</a></li>
  <li><a href="#prompt-genome">Prompt Genome</a></li>
  <li><a href="#google-flights-mcp-server">Google Flights MCP Server</a></li>
  <li><a href="#digital-yusuf">Digital Yusuf</a></li>
  <li><a href="#daily-project-ideas">Daily Project Ideas</a></li>
  <li><a href="#claudebot">ClaudeBot</a></li>
  <li><a href="#cs-prof-vs-gemini-prompts">CS Prof vs Gemini Prompts</a></li>
  <li><a href="#history-of-ai-slides-by-gemini-pro">History of AI slides by Gemini Pro</a></li>
</ul>
<h4 class="toc-group">Teaching with AI: Tutors, Papers &amp; Talks</h4>
<ul>
  <li><a href="#ai-for-professors">AI for Professors</a></li>
  <li><a href="#assignment-stress-test">Assignment Stress Test</a></li>
  <li><a href="#code-viva">Code Viva</a></li>
  <li><a href="#where-does-it-say">Where Does It Say</a></li>
  <li><a href="#digital-student-assistant">Digital Student Assistant</a></li>
  <li><a href="#claude-for-stem-professors">Claude for STEM Professors</a></li>
  <li><a href="#teaching-an-llm-tutor-to-withhold-the-answer">Teaching an LLM Tutor to Withhold the Answer</a></li>
  <li><a href="#teaching-intro-ai-when-the-tools-can-do-the-homework">Teaching Intro AI When the Tools Can Do the Homework</a></li>
  <li><a href="#building-with-ai-a-mini-workshop">Building with AI: a mini workshop</a></li>
  <li><a href="#computing-power-and-political-power">Computing Power and Political Power</a></li>
  <li><a href="#playful-interactions-with-ai">Playful Interactions with AI</a></li>
</ul>
<h4 class="toc-group">AI Ethics Classroom Exercises</h4>
<ul>
  <li><a href="#the-ai-grading-paradox">The AI Grading Paradox</a></li>
  <li><a href="#the-ai-learners-dilemma">The AI Learner&rsquo;s Dilemma</a></li>
  <li><a href="#the-algorithmic-professor-ai-ethics-in-the-classroom">The Algorithmic Professor? AI Ethics in the Classroom</a></li>
</ul>
<h4 class="toc-group">Course &amp; Department Tools</h4>
<ul>
  <li><a href="#myuni">MyUni</a></li>
  <li><a href="#dossier-comment-reflector">Dossier Comment Reflector</a></li>
  <li><a href="#student-journey-check">Student Journey Check</a></li>
  <li><a href="#net-units">Net Units</a></li>
  <li><a href="#letter-ledger">Letter Ledger</a></li>
  <li><a href="#css-scheduler">CSS Scheduler</a></li>
  <li><a href="#how-of-happiness-quizzes">How of Happiness Quizzes</a></li>
  <li><a href="#choose-your-own-adventure">Choose Your Own Adventure</a></li>
  <li><a href="#uw-course--professor-finder">UW Course &amp; Professor Finder</a></li>
</ul>
<h4 class="toc-group">Grades &amp; Evaluations</h4>
<ul>
  <li><a href="#canvas-group-evaluate">Canvas Group Evaluate</a></li>
  <li><a href="#grade-histogram-plotter">Grade Histogram Plotter (offline)</a></li>
  <li><a href="#grade-statistics">Grade Statistics</a></li>
  <li><a href="#teaching-evaluation-graph-generator">Teaching Evaluation Graph Generator</a></li>
</ul>
<h4 class="toc-group">Sharing, Voting &amp; Scheduling</h4>
<ul>
  <li><a href="#study-buddy-matchmaker">Study Buddy Matchmaker</a></li>
  <li><a href="#summit-navigator">Summit Navigator</a></li>
  <li><a href="#pastemd">PasteMD</a></li>
  <li><a href="#upvoteme">UpvoteMe</a></li>
  <li><a href="#rankme">RankMe (offline)</a></li>
  <li><a href="#ranked-voting">Ranked Voting</a></li>
  <li><a href="#meetme--joint-meeting-finder">MeetMe</a></li>
</ul>
</nav>

### [Nobody Said That](https://nobody-said-that.hintwise.org)

"AI makes things up" is easy to say and hard to show. Nobody Said That shows it with an AI small enough to take apart. The AI has read a short notebook, and every line in it is true: penguins are birds that swim, owls are birds that fly at night, swifts are birds that fly for months, penguins lay eggs. Asked to finish "Penguins are", it says "Penguins are birds that fly at night." No line says that. Your job is to find the lines that made it say it. Cross some out and press Retrain, and the AI reads only what is left and answers again. The case is solved when its sentence is, word for word, one of the lines still in the notebook, and the fewer lines you cross out the better. Stuck? Press any word of the false sentence to see what the AI counted before it chose that word. Once a case is solved, the page shows which true lines each piece of the false sentence came from, and what the AI would have said had it remembered more words. There are 24 cases in four chapters, from one bad line to notebooks of fourteen. "Make your own" lets you write a notebook of 3 to 16 true sentences, pick one of the things the AI says that none of your lines say, and send it to a friend as a link. The lines travel in the link itself, and HintWise's server never receives them. You do not need an account to play; signing in only keeps your progress across devices. It is for anyone who likes a short puzzle, and for anyone teaching an AI course who wants to show a class, on a projector, where a false sentence comes from.

The honest limitation is that the AI is a word counter, not a chatbot. It looks at its last two words and picks the word that came after them most often in its notebook. Large chatbots are far bigger and built differently, so the game shows one way a likely sentence can still be false, and says nothing about how any particular product works. They too are built to produce likely words, though, and likely is not the same as checked. The counting runs in your browser and no model is called, which also means the answers are in the page's code, so there is no leaderboard: it could not be honest. A notebook of your own works only in a language that puts spaces between words.

README: [github.com/pisanuw/claude-built-apps/tree/main/nobody-said-that](https://github.com/pisanuw/claude-built-apps/tree/main/nobody-said-that)

(Last update December 2026)

### [Will It Stop?](https://will-it-stop.hintwise.org)

Start with 27 in the red jar. If red is even, halve it; otherwise triple it and add 1. Stop when red is 1. Does it ever stop? It does, after 111 turns, on the way climbing as high as 9,232. Will It Stop? is a daily puzzle built on that question. Every program is a few plain sentences about jars of counters ("Start: red 13. Stop when red is even. Otherwise: take 4 from red."), so no programming background is needed. You read it, stake 10, 25 or 50 play chips on "It stops" or "It never stops", and watch it run. The referee is plain code that runs in your browser, not a language model, and every verdict comes with a reason you can check: it stopped after so many turns; the jars came back to exactly where they were at an earlier turn, so it goes round for ever; or something stays true every turn ("red is always odd") that rules out the stop. "Check it yourself" steps through the run turn by turn. Everyone gets the same five programs each day, from gentle to tricky, a three-line score to share, and, under each result, how everyone else called it once ten bets are in. When five are not enough there is "More programs"; "Make your own", which builds a program from the same words, asks the referee to prove it, and copies a challenge link for a friend; and "Why?", which walks through Contrary, the program that does the opposite of whatever you predict, to show why no program can judge every program (Turing, 1936). "The one nobody knows" is the 27 program again, the Collatz problem: try any start up to a million. Computers have checked every start below 2^71 and all of them stop. Nobody has proved it. Everything plays without signing in; signing in only keeps your record across devices. It is for anyone who likes a daily puzzle, and for a CS teacher who wants a class to feel the halting problem before seeing the proof.

The honest limitation is that the referee proves only what it can say in one of its few sentences. For some programs it cannot prove either answer. Those never appear in the daily set, and in "Make your own" it says so and the program cannot be a challenge. That is the halting problem showing up in a game about the halting problem. The little language is small on purpose, too: one to three jars, at most three "if" lines, six actions, so the programs stay short enough to read.

README: [github.com/pisanuw/claude-built-apps/tree/main/will-it-stop](https://github.com/pisanuw/claude-built-apps/tree/main/will-it-stop)

(Last update December 2026)

### [Two Losing Games](https://two-losing-games.hintwise.org)

Game A is a coin that wins 49.5% of the time, so it slowly loses chips. Game B loses chips too. Mix them the right way and your chips climb. That is Parrondo's paradox, and reading about it is much less convincing than watching it happen. Two Losing Games lets you watch, and then hunt for better mixes. Press **Play game A**, then **Play game B**: 1,000 players each play 1,000 turns from 100 chips, the chart draws their average, and both sink (-10.0 and -8.7 chips per 1,000 turns). Then type a pattern of A and B, up to 20 letters, which repeats for the whole run. The page suggests ABB. It climbs, +57.4. Every run gets a verdict (Climbs, Sinks or Barely moves) and an exact drift, worked out from a Markov chain on the chips mod 3 and the place in the pattern, never estimated from the simulation. So the drift is the same every time, and only the simulated average changes with the luck of the run. **New luck** runs it again with another seed, and **Show 5 single players** draws five of the players, to show how much wider one player's luck is than the effect. Until a pattern climbs, game B is described only as "has a secret". Then **Why does that work?** opens. B has a bad coin that it uses when your chips are a multiple of 3. You can toss turn by turn, watch a dial, and see that mixing in A makes B land on its bad coin less often (30.7% of its turns with ABB, against 38.4% alone). It ends with a player who can see the dial and chooses each turn, +314.5, next to a fixed pattern, which is a plan made in advance that never looks at your chips. There are six goals. The first is just to climb, and the rest go from "Use more A than B, and still climb" to "Beat ABB" and "The best there is: +65.2", each with a hint. Every pattern you run goes into a list, best first, and a rotation or a repeat counts as the same strategy. Each run has its own address, so a teacher can open one on the projector, and **Challenge a friend** copies your best drift without the pattern, so your friend still has to find it. No account needed. Signing in (Google or a code sent to your email) keeps your list on every device. It is for anyone who likes a puzzle and understands a coin toss, and for teachers of probability who want a two-minute demonstration with numbers that hold up.

The honest limitation is that the trick only works because game B's odds depend on your chips. It is a lesson in probability, not a way to beat a casino, and the chips are play chips only. The effect is also small. One player's 1,000 turns wander by about 32 chips, more than most patterns gain, which is why the page shows the average of 1,000 players and the exact drift instead of a single game. The two games are fixed: you cannot change the odds or try other versions of the paradox. And the answers to the goals can be read in the source on GitHub. There is no leaderboard, so that is fine.

README: [github.com/pisanuw/claude-built-apps/tree/main/two-losing-games](https://github.com/pisanuw/claude-built-apps/tree/main/two-losing-games)

(Last update December 2026)

### [Share-a-Deck](https://share-a-deck.hintwise.org)

The forehead-guessing game is simple. One person holds up a word, the others give clues, and you guess it before the time runs out. Teachers use it for vocabulary review and families play it at game night. The decks are the problem. The phone apps keep most of theirs behind a purchase or a weekly charge, a topic deck on a teacher marketplace costs a few dollars, and the deck you actually want (this week's spelling words, the animals from Friday's field trip) is not for sale anywhere. So somebody writes cards on paper. Share-a-Deck lets an adult make the deck instead. Type a topic and the deck maker writes the cards (with your own Anthropic key, or signed in on HintWise's, which has a daily limit), or paste a list you already have: one word a line, words separated by commas, or two columns copied from a spreadsheet, where the second column becomes the clue. Change, add or remove cards before you play; a card that does not pass the kid-safe check is marked and left out. There are also ten starter decks, from animals and food to space and actions to act out. Every deck plays four ways. On one phone: a 3-2-1 countdown, a timer and big Correct and Pass buttons, or tilt the phone down for Correct and up for Pass, with 1 to 6 teams taking turns and keeping score. On the classroom projector: one big word, a timer bar and the teams' scores, with keys a presentation clicker can press. As the imposter word game: everyone but the imposters gets the same secret word, the phone goes round, you talk, vote and reveal. And on paper: twelve cards to a page on Letter or A4, with dotted cut lines. Sign in to save a deck (accounts are for adults), press Share, and anyone who opens the link plays it without signing in. Another adult can sign in and make their own copy to change. Players are never asked to sign in, and the words, scores and names stay on their device. It is for K-12 and language teachers, parents, and anyone running a game night with kids in the room.

The honest limitation is the "kid-safe" part. The check on shared decks is a word list (English and the most common Spanish and French terms) plus the care of the model that writes the cards. That is not a promise that every deck is perfect, and text in other scripts is not checked by the list at all. So every shared deck has a **Report this deck** button, and after reports from three different browsers the deck is hidden until an admin has a look. A private window counts as another browser, so one determined person can hide a perfectly good deck until then. Have a look over the cards before you share. Tilt has not yet been checked on a real phone, so if it misfires on yours, keep to the buttons.

README: [github.com/pisanuw/claude-built-apps/tree/main/share-a-deck](https://github.com/pisanuw/claude-built-apps/tree/main/share-a-deck)

(Last update December 2026)

### [Worst Case Workshop](https://worst-case-workshop.hintwise.org)

Ask what makes quicksort slow and the textbook answer is sorted input. That depends on the pivot. Worst Case Workshop uses the median of the first, middle and last card, and with that pivot sorted cards cost less than an average shuffle. So what does make it slow? The page gives you twenty cards numbered 1 to 20 and lets you find out. Swap two cards (drag one onto the other, press one and then the other, or use the keyboard) and it sorts them again and shows how many comparisons it took, with "Up", "Down" or "No change" beside the count. Sorted cards cost 68, an average shuffle about 80. Par is 118, the count reached by McIlroy's adversary (M. Douglas McIlroy, "A Killer Adversary for Quicksort", 1999), a program that makes up its input while the sort runs. "Where the comparisons go" lists every call of the sort, indented by depth, with what each cost, so you can see which splits to make more lopsided. "Watch the adversary" plays McIlroy's trick one comparison at a time: the cards start blank, and a card gets a number only when the sort compares two blank ones. At the end it is one ordinary arrangement, and "Use these cards" brings it back to the workshop, where one swap beats it. A size slider shows why any of this matters: at 20 cards the adversary costs 1.7 times as much as sorted order, at 1,000 cards it is 250,998 comparisons against 8,963, 28 times as much. "Copy link" puts an arrangement in a link, for a friend or for a student to hand in, and anyone who opens it can check the count. No account needed. Signed in, your saved arrangements follow you to another device. It is for anyone who likes an optimisation puzzle, and for CS students and teachers who want to watch an adversary argument run instead of reading one.

The honest limitation is that the numbers belong to this one quicksort: median of three for the pivot, and a partition that keeps each side in its original order. Many textbooks print a version that rearranges the cards in place, and with that version the same cards give other counts, so the 118 and the 127 here are not every quicksort's. The puzzle uses this version because with the in-place one two swaps from sorted order already reach the maximum, which is not much of a puzzle. The other limit is that the puzzle has a ceiling. 127 is the most any arrangement of 20 cards can cost, "How it works" explains why behind a spoiler, and the page says so when you get there. After that there is nothing left to beat.

README: [github.com/pisanuw/claude-built-apps/tree/main/worst-case-workshop](https://github.com/pisanuw/claude-built-apps/tree/main/worst-case-workshop)

(Last update December 2026)

### [Tangle to Untie](https://tangle-to-untie.hintwise.org)

Most puzzles reward making things a little simpler with every move. This one does not. Tangle to Untie gives you a loop with 11 crossings that looks knotted and is not. It is Goeritz's unknot from 1934, redrawn on a grid, taken from Kauffman and Lambropoulou's paper on hard unknots and checked with the topology program Regina. You untie it with the three Reidemeister moves, the true moves of knot theory: twist or untwist a loop, push one strand over another or pull two apart, and slide a strand across a crossing. At the start, not one move makes the loop smaller, or even keeps it the same size. All you can do is add crossings. Of the 88 possible first twists, only 14 open up a slide. Tap a strand to twist it, tap a lit region to untwist, pull apart or slide, and a small chart shows your crossing count after every move. On the quickest way it goes up to 12, stays flat for two slides and drops to 10. Then the lit moves get it down to 9 and stop, and you have to go up again. Without going above 12, the shortest way to a plain circle is 18 moves. There is Undo, a Hint that shows the next move (the winning panel counts how many you took), a one-minute warm-up on a smaller loop, a "Watch a solution" button that asks first, since it gives the puzzle away, and a How it works page that shows the moves and where the loop comes from. Copy link shares your line of moves, and whoever opens it can replay it step by step or play on from any step. It works on a phone or a computer, and with a keyboard alone, and never asks you to sign in to play. Signing in only keeps your solves. It is for anyone with a few minutes and a liking for puzzles, and for teachers of algorithms, AI or discrete maths who want a hands-on case where every obvious step is blocked and the way down starts by going up.

The honest limitation is the drawing. The loop is drawn on a grid, so it looks more like a circuit diagram than a piece of rope, and the drawing can turn and shift between moves. It also plays in the plane: every move happens inside one region of the drawing, and nothing goes round the back of the page. And the 18 is the fewest moves for a way that never goes above 12 crossings. Whether a way that climbs higher is shorter was not checked.

README: [github.com/pisanuw/claude-built-apps/tree/main/tangle-to-untie](https://github.com/pisanuw/claude-built-apps/tree/main/tangle-to-untie)

(Last update December 2026)

### [Sorting Network Golf](https://sorting-network-golf.hintwise.org)

A sorting network is a sort with no loops and no ifs. Values travel along wires, and a comparator joining two wires puts the smaller value on the upper one. The same comparators run in the same order whatever the input, so the whole question is which ones to add, and how few you can get away with. Sorting Network Golf turns that into a course of seven holes, from 2 wires to 8. Click one wire, then another, to add a comparator (dragging, tapping two wires on a phone, or typing two wire numbers works too). The line above the board counts how many inputs of 0s and 1s still come out wrong, and the board follows one of them through your network: a 1 is drawn thicker than a 0, a comparator that swapped is outlined, and each output in the wrong place is circled, so you can see where it still goes wrong. A comparator that never swaps anything is drawn dashed, with "Does nothing: remove it". Each hole has a par, the proven fewest comparators for that many wires (1, 3, 5, 9, 12, 16 and 19), and you are scored like golf: Par, Bogey, Double bogey. Par cannot be beaten, only matched. When a hole sorts, a list of real numbers runs through your network and comes out in order, and "How it works" explains why checking the 16 inputs of 0s and 1s on 4 wires proves the network sorts every list of 4 numbers. Your best scores stay in your browser. "Copy link" sends a friend your card. The page checks every network in the link again, so a card cannot claim more than its networks earn, and each of your networks stays hidden until the friend chooses to spoil that hole. No account, nothing to sign up for. It is for anyone who likes a puzzle, no coding or maths needed, and for teachers who want students to see why 0s and 1s are enough.

The honest limitation is that two of the pars are borrowed. The game's own tests search every network for 2 to 6 wires and confirm those pars, but the pars for 7 and 8 wires (16 and 19) come from published proofs and are not proved again here. The best networks for every hole are published too, so a card proves your networks sort, not that you found them yourself. Golf works on the honour system too. Progress is kept in one browser on one device, so a new laptop starts from nothing.

README: [github.com/pisanuw/claude-built-apps/tree/main/sorting-network-golf](https://github.com/pisanuw/claude-built-apps/tree/main/sorting-network-golf)

(Last update December 2026)

### [Frank Verdict](https://frank-verdict.hintwise.org)

Is it a hot dog? Frank Verdict answers that question and no other. The idea comes from a joke in the TV series *Silicon Valley* (the app has no connection with the show or its makers). Point your phone's camera at your lunch, or choose a photo, and it says "Hot dog.", "Not a hot dog." or "Hard to say.", with a score out of 100. The bet was to do it without a server. The image network is small enough (3.5 MB) to send to your browser and run there, so your photo is never uploaded or saved, and a check costs nothing to run. The network is EfficientNet-Lite0, which already knows a thousand kinds of things, hot dogs included. It does not know french fries, and often called them a hot dog. So I had its last layer replaced with one trained on this single question. On the test photos, the original found about 76% of the hot dogs and the new layer 91%, with no more false alarms. "Hard to say" is there on purpose: when the score lands in the middle, it tells you to move closer and try again instead of guessing. It is free and there is no sign-in. It is for anyone with a phone and a doubtful sandwich, and it makes a small example of transfer learning if you teach that.

The honest limitation is that it gets some wrong. Of 280 photos of hot dogs it found 256, was unsure about 9 and said no to 15. It misses hot dogs that are small in the photo or hidden under fries, cheese or lettuce. Of 1,032 photos of other things it called 5 a hot dog, including a pizza, tacos in a box and a lobster tail with carrots. Toys, drawings and an empty bun fool it too. Take the numbers with some salt: the network may have seen some of those photos when it was first trained, and the cut-offs between the three answers were picked while looking at the same results. The new layer was trained on public photo collections that do not say what licence their photos are under. None of the photos are in the app or its repository.

README: [github.com/pisan-labs/frank-verdict](https://github.com/pisan-labs/frank-verdict)

(Last update December 2026)

### [Let Me Claude That](https://letmeclaudethat.hintwise.org)

Someone asks you a question Claude could have answered. You can answer it yourself, or you can send them a link. Let Me Claude That is in the spirit of Let Me Google That For You, with one difference: the link shows the real answer. Type the question (up to 500 characters) and pick a tone: Snarky, Kind, or Teach, which adds up to three tips on asking a better question. The tone changes the captions, never the answer. The answer is made once, when you make the link, by Claude Haiku through HintWise (a limited number of free answers each day), or with your own Anthropic key, which goes from your browser straight to Anthropic and never to HintWise. The person you send it to sees a replay on a mock chat page: `claude.ai` typed into an address bar, their question typed in, and the AI-made answer streaming in, with a line saying where it came from. Opening the link never asks Claude again. At the end, "Continue in Claude" opens the real claude.ai with the question filled in. There is no sign-up. Anyone with the link can read it, and the browser that made it can delete it. It is for anyone who answers the same questions over and over. Nothing fancy.

The honest limitation is the hand-off. "Continue in Claude" fills in the question through an address claude.ai accepts today. If claude.ai stops accepting it, the button opens an empty chat and you paste the question yourself. Not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic, PBC.

README: [github.com/pisan-labs/let-me-claude-that-for-you](https://github.com/pisan-labs/let-me-claude-that-for-you)

(Last update December 2026)

### [Term Puzzle Season](https://term-puzzle-season.hintwise.org)

Coding puzzles are a good way to get students writing small programs for fun. The big December puzzle event is the one most people know, but it runs on its own calendar, the later puzzles are too hard for most students, and the leaderboard rewards whoever is awake when a puzzle opens. Term Puzzle Season lets an instructor or a coding-club adviser run a short season of their own, at the group's level and during the group's term. Sign in, make a group, and it comes with a two-week warm-up season and its first puzzle, Lantern Row, already open. The library has six original puzzles, two at each of three levels: Lantern Row and Bakery Queue (loops, parsing, sorting), Seed Trays and Postcard Swaps (grids, flood fill, graphs), and Stepping Stones and Vault Clock (dynamic programming, cycles). Vault Clock's second stage asks for the value after 10^15 steps, so a plain loop would take months. "Try it" shows an example input and its answers before you add a puzzle. You choose daily or weekly, when each puzzle opens and how long it stays open, in the group's time zone, and the season's rule on AI help ("allowed", "allowed if you say so" or "no AI help"), which players see on every puzzle. Players join with a code and a nickname, never their email, and each gets their own input with one checked answer, so answers cannot simply be passed around. The board counts the days (or weeks) each player solved and their streaks, never speed. You can share a read-only link to it and download it as CSV. You can also add a puzzle of your own: a statement and a spreadsheet of inputs and answers saved as CSV. The answers are turned into salted hashes in your browser before anything is sent, so the app never stores them. It is free, opt-in and ungraded, and players must be 13 or older. It is for CS instructors, coding-club advisers, and anyone who wants their group writing a little code every day.

The honest limitation is that it cannot stop a player from asking an AI, and it does not try. The library's solvers are published with the app's source too, so a player who runs one on their own input gets their answer. Per-player inputs stop answers going around the group. They do not stop that. That is why the board counts showing up instead of speed, why every puzzle shows the season's rule on AI help, and why seasons are ungraded. The library is small, six puzzles, and the app sends no email, so nobody gets a reminder when a puzzle opens. Players have to come back on their own. That is sort of the point. Player data is deleted after the season, 30 days after the last puzzle closes unless the organiser picks another number (7 to 365), so download the board first.

README: [github.com/pisanuw/claude-built-apps/tree/main/term-puzzle-season](https://github.com/pisanuw/claude-built-apps/tree/main/term-puzzle-season)

(Last update December 2026)

### [MyUni](https://myuni.top)

Choosing a section at UW usually means asking around, reading RateMyProfessors, or guessing. The university's own course evaluation results would help, but they are not easy to find. MyUni puts them next to the schedule for all three UW campuses, Seattle, Bothell and Tacoma. It covers every course and instructor in the UW time schedules from Autumn 2020 to Spring 2026, about 13,700 courses and 12,600 instructors. The evaluation numbers (IASystem) came from the university through a public records request. One search box on the home page finds any department, course or professor. Each has its own page: a course page quotes the catalog description, lists who has taught it and how each section was rated; a professor page lists what they have taught, with their evaluations; a department page lists, for each quarter, the top-rated instructors, the ones with the lightest workload, and the ones students found most worth the time. The plain-language summaries of the numbers come from fixed rules over the numbers, not from a language model, and the rules for the lists are on the methodology page. RateMyProfessors is linked, never copied. Every page is plain HTML built ahead of time, about 27,000 of them, so search engines can read it, and the app takes over in the browser. It is for students choosing sections, and for anyone curious how a course has been taught over the years.

The honest limitation is that the data stops at Spring 2026 and is rebuilt by hand, so it is not the current quarter. Evaluation numbers come from the students who answered, which for some sections is only a handful, and the pages say when a sample is small. Instructor names come from the time schedule, which sometimes spells the same person two ways or gives only an initial; I merge the obvious cases, and names with only an initial get no summary because they may be several people. MyUni is not affiliated with UW, and it shows ads. Corrections are welcome through the about page.

(Last update December 2026)

### [AI for Professors](https://ai-for-professors.hintwise.org)

Most advice to faculty about AI is either a ban or a list of prompts. Neither helps much with the questions that come up in an actual course: what are students really doing with these tools, will my assignments still measure anything, can a detector tell me who cheated, and what should my syllabus say? AI for Professors is a free course for anyone who teaches at a college or university, and it tries to answer them. There are twenty short modules, about nine hours in all, in five parts: foundations (a short history, how language models work and why they get things wrong, choosing one), working with Claude (setting it up, prompting, privacy and your institution's rules, your own materials), what students are doing (how they use AI, why detectors fail, writing a course policy, teaching students to use it well), designing assignments and assessment (stress-testing your own assignments, redesigning them, exams, playbooks by discipline), and teaching and research with Claude. Every module stands on its own. Each has a short quiz drawn from a larger pool, an "In your course" box for your own notes, and worked examples that were actually run in Claude, transcripts included. Ten small projects, 15 to 25 minutes each, have you build something for your own course, and a gallery lets people share what they made. You do not need to sign in to start. Progress stays in your browser, and if you sign in it follows you to another device.

The honest limitation is that it is a snapshot. The tools change every few months, and the sources behind each module were checked in December 2026. One module (redesigning assignments) and an optional sixth part on building your own small apps are still marked Draft, because not every source behind them has been read yet, and the certificate is only a preview: you cannot claim one yet. The worked examples use Claude because that is what I use. The ideas carry over to other assistants; the steps and screenshots do not. The text is CC BY 4.0, so you can reuse it in your own workshops.

README: [github.com/pisan-labs/ai-for-professors](https://github.com/pisan-labs/ai-for-professors)

(Last update December 2026)

### [Brick by Constraint](https://brick-by-constraint.hintwise.org)

You can draw almost anything with little cubes in MagicaVoxel. Building it out of real bricks is another matter: you have to choose the bricks, stagger the joints so the wall does not come apart, and find out whether that overhang is held up by anything before you buy the parts. The usual way is to place every brick by hand in a design program. Or build it and watch it fall over. Brick by Constraint does the first pass for you, in the browser. Open a `.vox` file, a picture (white is tall), draw the layers on a grid, or pick one of six samples, and it covers every cell with one of eleven standard bricks from 1x1 to 2x8, one colour to a brick, scanning every other layer from the far corner so the seams stagger the way builders stagger them. Then it checks the model stud by stud. A union-find over the bricks that share a stud gives the pieces, and each brick is grounded, hung (held only by a brick above it), floating, or sitting on a single stud. Floating bricks get a red hatch, and **Add supports** drops a column under each one. **Improve the layout** runs a seeded local search (merge two bricks, split one, retile a small patch) that never makes the verdict worse and goes for fewer bricks and fewer seams stacked over each other; Undo takes it back. You get numbered build steps, twelve bricks at most to a step, a parts list with part numbers that downloads as CSV, and an `.ldr` file for LDraw programs such as LeoCAD and LDView. None of that needs an account. Signed in, you can save models and share a link that shows the check, the 3D view and the steps. It is for people who design their own models, voxel artists who want one on the shelf, and anyone who wants to show students union-find and local search doing a real job.

The honest limitation is that it checks connections, not physics. It knows which bricks sit on which studs. It does not know weight, how hard studs grip, or glue, so a tall model that "holds together" here can still tip over, and a long overhang can still sag. Treat it as a guide. The parts are only the eleven bricks, all one layer high: no plates, tiles or slopes. A model larger than 48 cells on a side, or with more than 8,000 cells, is scaled down to fit. The search also has its own opinions. A brick costs 10 and a stacked seam costs 3, so on a big solid block it will sometimes use more bricks to get rid of seams, and the card tells you it did.

README: [github.com/pisanuw/claude-built-apps/tree/main/brick-by-constraint](https://github.com/pisanuw/claude-built-apps/tree/main/brick-by-constraint)

(Last update December 2026)

### [Bot Ladder](https://bot-ladder.hintwise.org)

Bot Ladder is a tiny real-time strategy game that you do not play with the mouse. You write a bot in JavaScript, a function that runs every tick, and the bot plays for you: workers mine ore, ore buys more workers, a barracks, marines and brutes, and you win by destroying the other side's base. Screeps and the StarCraft bot ladders are there for the big version, but they take some setting up before your first match. Here you open the page (no sign-in), pick one of four house bots, a map and a seed, press Run, and a few seconds later you are watching the match in your browser. The viewer steps tick by tick, shades what each side could not see, and has a bot console with your log lines, your errors and the commands the game dropped, each with the reason (the first 100 a match; after that it says it cut them off). The starter bot mines and never fights. It loses to the Rusher. Making it win is the first job. For ideas, the Samples list has five more bots, each with a different plan (Guard post, Brute push, Scout and raid, Economy boom and Focus fire) and a comment on every order it gives, that you can open in the editor and run. Signed in, you can save versions of your bots and enter one in a ladder, where the server plays every entered bot against the others and the house bots, on every map and from both sides, and keeps an Elo rating and a win rate with its range. A teacher can make a private class ladder, give the students a join code, and read the code of the bots they enter. There is also an Agent bots ladder for bots written by a coding agent: one button downloads a Markdown file with the rules, the API and the starter bot to hand to the agent. It is for hobbyists who like to tinker, instructors who want a class project with a scoreboard, and anyone curious how an agent's bot does next to a person's.

The first ladder rounds ran on 9 December, three on Agent bots and one on Human bots. The only players in them were the three house bots, and the Rusher came out on top of both ladders. Nobody else's bot had entered yet. A bot is code from a stranger, so it runs in QuickJS, a small interpreter compiled to WebAssembly, with no network, no `Math.random` and a clock stuck at 1 January 1970. Each tick gets a fixed amount of work and each bot 16 MB. A bot that goes over its budget on 100 ticks forfeits, and one that copies a big list on every tick runs out sooner than you would think. The game is small on purpose: three maps, three kinds of unit, one building to build. Rounds run on a schedule on a shared server, at most 600 ladder matches a day across all ladders, so a new entry waits for the next round, and ladder replays are kept for the latest few rounds only. The agent track is on the honour system. You write which agent wrote the bot and with what prompt or time limit, and the standings mark it "self-declared", because Bot Ladder cannot check it.

README: [github.com/pisanuw/claude-built-apps/tree/main/bot-ladder](https://github.com/pisanuw/claude-built-apps/tree/main/bot-ladder)

(Last update December 2026)

### [Heard-As Check](https://heard-as-check.hintwise.org)

A validator such as veraPDF tells you whether a tagged PDF follows the rules of PDF/UA. It does not tell you what a listener hears. An issue on fulgur, a tool that makes tagged PDFs, put it in one line: "veraPDF's PDF/UA-1 check passes all three, but assistive technology reads the text wrong". The faults were right-to-left lines read backwards, a missing language and a repeated heading title. Heard-As Check is for the people who build tools like that (HTML-to-PDF pipelines, Typst and LaTeX tagging, report and invoice generators) and for small PDF-remediation teams. Drop a tagged PDF and it shows, page by page, what a PDF viewer's tagged layer hands to a screen reader, the reading your structure tree intended, where the two differ, and veraPDF's verdict beside them. That is where the faults a validator lets through show up: a figure with no description, a table whose header cells do not fit, Hebrew or Arabic stored in visual order, text read in another order than the tags say. Quirks of the viewer itself are listed apart and not counted against your file. Three recorded examples open without signing in. Signed in, you get 20 checks a day, can save each version of a document and compare any two runs, and can add a step to your GitHub CI that fails the pull request when a file has a new fault. Your PDF is deleted when the check ends.

The honest limitation is that it is a simulation, not a screen reader. The reading comes from one pinned viewer, pdf.js in Chromium, and NVDA, JAWS, VoiceOver and Acrobat each build their own, so they may hear the same file differently. Forms, spoken math and scanned pages are not covered. It is for catching regressions in what your tool makes, next to a validator. Before a release that matters, you still want a real screen reader.

README: [github.com/pisanuw/claude-built-apps/tree/main/heard-as-check](https://github.com/pisanuw/claude-built-apps/tree/main/heard-as-check)

(Last update November 2026)

### [Tagging Doctor](https://tagging-doctor.hintwise.org)

A lot of math, statistics, CS and physics courses run on years of LaTeX lecture notes, problem sets and exams. To make the PDFs accessible, the usual advice is "turn on tagging". Then the template breaks and nobody can tell you why. Tagging Doctor tries to. Drop a zip of a LaTeX project (or one `.tex` file) and in a few seconds it lists each class and package that blocks a tagged PDF, the file and line where it is loaded, what the LaTeX Project's tagging status list says about it, and a suggested fix. The scan runs in your browser, so nothing is uploaded for it. It suggests fixes you accept one at a time, gives you a patched copy with a diff, and drafts alt text for figures (with your own key, or HintWise's, which has a daily limit). Sign in to save scans under a course, see the whole course in one report, and run a real LuaLaTeX compile with a PDF/UA-2 check from veraPDF.

It does not make a document accessible, and tagging in LaTeX is still a work in progress. Common packages such as `caption` and `pgfplots` are blockers today, so most real course documents will show a few. Beamer cannot be tagged at all. The test document, 22 pages of lecture notes with equations and TikZ pictures, went from 4,785 failed PDF/UA checks to 181 with the default fixes. That is progress. It is not a pass. The rest needs work by hand.

README: [github.com/pisanuw/claude-built-apps/tree/main/tagging-doctor](https://github.com/pisanuw/claude-built-apps/tree/main/tagging-doctor)

(Last update November 2026)

### [Screen Reader Journeys](https://screen-reader-journeys.hintwise.org)

Most accessibility checkers look at a page and list what is wrong with the markup. A screen reader user does not read markup. They press Tab, hear something (or nothing), and press Tab again. Screen Reader Journeys tries to record that. Sign in, give a public web address and pick a journey such as "Home page: Tab order", and a real browser on the server walks the page by keyboard. The report lists every stop, what a screen reader would announce there, and the checks that pass or fail: a button with no name, focus landing inside something hidden from screen readers, no visible focus, a keyboard trap, an announcement that never comes. It was built to test the STEM Accessibility project's braille, tactile-graphic and sonification features, and the Tab-order journey works on any public site. It is for web developers, designers and accessibility testers who want to hear their pages without installing a screen reader.

The transcripts are evidence for a person reviewing a change. They do not replace testing with real screen readers, or with the people who use them. It also runs on a free server. The first visit after a quiet spell can take up to a minute while it wakes up, each person gets 10 runs a day and everyone together 40, and a run with several journeys or both modes (the accessibility-tree walker and the emulated screen reader) can hit the 15-minute limit. Start small.

README: [github.com/pisan-labs/screen-reader-journeys](https://github.com/pisan-labs/screen-reader-journeys)

(Last update November 2026)

### [Delivery Canary](https://delivery-canary.hintwise.org)

People who sell files on Shopify (sewing patterns, ebooks, presets, printables) rely on a delivery app to email a download link after each sale, and nothing tells them when that email stops reaching buyers. On the Shopify community forum a seller found her download emails going to customers' spam or promotions and wrote "I've tried everything in terms of verification ... with no luck"; a Sky Pilot review says the same, "emails go to customer's spam". Shopify's own help page says the download destination "isn't monitored" and tells merchants to place a test order themselves, which nobody keeps doing. Delivery Canary places that test order for you. You connect your shop with a small app you create in Shopify's Dev Dashboard, keep a Gmail account just for test orders, and pick a download product. Weekly or daily, it places a free, tagged order addressed to that inbox, waits for the download email, and records how long it took, whether Gmail put it in the Inbox, Promotions or Spam, whether it passed the sender checks Gmail uses (SPF, DKIM, DMARC), and whether the link still gives the same file as your saved copy. When the email lands in Spam, never comes, or the link fails, it emails you, with a weekly digest if you want one and an 8-week table of where your canaries landed.

It also works without connecting anything: drop in one delivery email to get the same findings with what to change, or drop Shopify's orders export to list paid download orders that were never delivered (customer names, emails and addresses are never read from the file). The honest limitation is that it measures one Gmail inbox, not Outlook or Yahoo, and it has not yet run against a real shop, so the first real canary may turn up a fix; whether every delivery app sends its email for an order made this way is still to be confirmed.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/delivery-canary/README.md) for more details on the code or try it at <https://delivery-canary.hintwise.org>

(Last update November 2026)

### [Qualified Overtime Checker](https://qualified-overtime-checker.hintwise.org)

From tax year 2026, every W-2 has to show the extra half of overtime pay on its own line, Box 12 code TT, and employees can deduct only what is reported there. Payroll software handles the simple case and not much else. On the QuickBooks community forum a user found the figure "didn't calculate at all" for staff with two overtime lines, and Intuit's moderator confirmed the feature does not handle several pay rates; on the accountants' forum a test W-2 from EasyAcct put the whole overtime pay in the box instead of the premium, and preparers expect to adjust every W-2 by hand. Qualified Overtime Checker does that check. Upload a timesheet export (Toast and QuickBooks Online time activities are recognised, any other CSV is mapped once) and type or upload the figures your payroll shows. It rebuilds every workweek the way the overtime rules define it, across pay periods and the year end, works out the regular rate from all the pay (two rates in a week, shift differentials, servers on a tip credit, bonuses spread back over the weeks they were earned in), and gives each employee's correct figure, the difference and the likely cause: a single rate where there were two, overtime counted per pay period, the whole overtime pay in the box, a bonus left out. You get an employer summary and a week-by-week worksheet per employee as PDFs, and the list of W-2s to correct. Social Security numbers are dropped the moment a file is read. A made-up employer shows the whole thing first.

Bookkeepers can keep one file per client, in the browser or, after signing in, in their account so it follows them to another computer. The honest limitation is that it reads exports rather than connecting to payroll, so you need a timesheet with dated hours, and it does not cover hospitals' 8-and-80 schedules, public-safety overtime or state daily overtime. It is a worksheet, not tax advice.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/qualified-overtime-checker/README.md) for more details on the code or try it at <https://qualified-overtime-checker.hintwise.org>

(Last update November 2026)

### [US Duty Price Sheet](https://us-duty-price-sheet.hintwise.org)

Since the US stopped letting small parcels in duty-free, a UK maker who posts a mug or a scarf to an American customer has to send it duty paid. Every product needs its own 10-digit US code (UK codes are not accepted), the duty has to go into the price or the postage before the sale, and the rates keep moving. Makers on the Folksy forum describe the result: one gave up on US postage because she could not find a suitable code, another worked out a tote bag at 17.6% on top of 10%, and the ones who cope keep their own spreadsheet and redo it by hand at every change. US Duty Price Sheet keeps that spreadsheet for them. Pick what you make, from silver earrings and cotton totes to knitted hats, candles and soft toys, and it suggests the codes makers usually choose between, with the official wording to check before you confirm one; anything else can be searched in the US tariff itself. It adds the code's own rate, the extra 10% on goods made in the UK and Royal Mail's handling fee, and gives either a US postage table (with an "each extra item" figure for Folksy postage profiles) or a separate US price that still leaves you your UK price after duty. Once your shop matches the sheet you save it, and when a rate, your postage or a product changes, it lists exactly which prices to update and why. You can also type in a different UK rate to see what it would do before it happens.

The idea was a hosted service that watches the US tariff every night and emails you. I built the version that runs in your browser, with a dated copy of the official US tariff data inside it, so your catalogue never leaves your computer. The honest limitation is that it only learns about a new US rate when the app's data is updated, and it never emails you. It is an estimate, not a customs ruling, and the postage prices are yours to enter, since Royal Mail changes them.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/us-duty-price-sheet/README.md) for more details on the code or try it at <https://us-duty-price-sheet.hintwise.org>

(Last update November 2026)

### [Donation Receipts](https://donation-receipts.hintwise.org)

Most gifts to a small charity, church or community group now arrive as bank transfers, so there is no invoice in Xero to send a receipt from. Treasurers say so in a long-running thread on Xero's ideas forum: they build receipts one by one in Word, or raise an invoice for every gift just to get a receipt out, and then spend days at the end of June adding up each donor's giving for their tax statement. A bookkeeper who looks after several charities wrote that her clients keep asking her for exactly this. Donation Receipts starts from the gifts already in your books. Export Xero's Account Transactions report, or your bank's CSV, and drop it in. It finds the money that came in, and suggests the donor for each gift from the bank text: "OSKO PAYMENT FROM JANE CITIZEN", "T TRAN", an envelope number on a cash deposit. It remembers what each donor's gifts look like, so next month most of them link with one click. Then it issues numbered receipts with your ABN and the deductible-gift wording (or the right wording if you are not a DGR, or the gift is under $2), voids a wrong receipt without ever reusing its number, and at 30 June gives every donor one statement listing their gifts and receipt numbers. The receipt register goes to the auditor as a spreadsheet, and bookkeepers can keep each client as a separate organisation. A made-up community pantry shows the whole year before you try your own books.

The idea was a hosted service connected to Xero that also sends the emails. I built the version that runs in your browser and reads the export instead, so donor details never leave your computer. The honest limitation is that it does not send anything itself: each email opens with the receipt in the message, and you attach the PDF. It also only knows Australian wording for now, and your records live in one browser, so the backup button matters.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/donation-receipts/README.md) for more details on the code or try it at <https://donation-receipts.hintwise.org>

(Last update November 2026)

### [Health Page Tracker Watch](https://health-page-tracker-watch.hintwise.org)

A small counseling practice's website is usually assembled from pieces: a booking widget, a chat box, an accessibility tool, an analytics tag, often an ad pixel someone added years ago. Each one tells its maker which page a visitor is on, and on a page about anxiety therapy, fertility or weight loss that can count as health information. Builders of these sites ask in public forums whether a widget sends anything from health pages and whether its maker will sign a Business Associate Agreement, and one accessibility plugin's maker confirmed this year that it sends the page address, IP address and device details and offered no BAA. Health Page Tracker Watch lists every outside company your booking, intake and service pages contact. You record those pages in your browser, or paste a page's source, and it says for each tool what it receives, whether it got the full page address, and what its maker says publicly about signing a BAA, from a hand-kept table of 82 common pixels, analytics and recording tools, chat and accessibility widgets, booking and practice systems, forms, fonts and maps. Tools that see what visitors do or type on a health page, from makers that do not sign a BAA, go to the top with options a web person can act on. Wellness businesses that HIPAA does not cover get the same findings explained in terms of consumer health data laws such as Washington's. Save the check, and next month it shows only what changed: a new tool, or an old one that spread onto the booking page after a plugin update. A made-up practice shows all of this before you try your own site.

The idea was a hosted service that crawls the site every month and emails you. I built the version that runs in your own browser instead, with a calendar reminder to bring you back, so nothing is uploaded. The honest limitation is the vendor table: it is kept by hand, vendors change their plans and terms, and where I could not confirm what a vendor offers it says "ask the vendor" rather than guess. It is a list of what your pages sent, not legal advice.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/health-page-tracker-watch/README.md) for more details on the code or try it at <https://health-page-tracker-watch.hintwise.org>

(Last update November 2026)

### [StepWise](https://stepwise.hintwise.org)

Data structures make sense when you can watch them change, and a textbook figure shows only the before and after. StepWise lets students pick a structure or algorithm, run their own operations on it, and step through what happens: every step comes with a plain explanation, the pseudocode line that is running is highlighted, and the variables are shown. Insert 10 20 30 40 50 25 into an AVL tree and you see each comparison, each height update and the rotation that fixes the imbalance, then you can step back and watch it again. The code can be shown as pseudocode, plain English or a real programming language, and a Present mode is there for lectures.

Anything a student builds can be shared as a link, embedded in Canvas, or saved as a file, so an instructor can hand out the exact tree to work on. The honest limitation: it is not finished. The catalog lists 108 structures and algorithms, and 60 of them are ready today; the rest show as coming.

See [README](https://github.com/pisan-labs/visualizing-data-structures/blob/main/README.md) for more details on the code or try it at <https://stepwise.hintwise.org>

(Last update November 2026)

### [Popup Check](https://popup-check.hintwise.org)

A small online shop adds an email sign-up popup with 15% off, an age gate, a cookie banner and a chat button, each through a different app. To the owner they all look fine. To a shopper using a screen reader, a popup like that can be a wall: focus never moves into it, the close button is a bare × that is read out as "times", and Escape does nothing. One store owner's review of a popular popup app this year says they were sued over exactly that, and most free checkers test the page as it looks before any popup appears. Popup Check is a bookmark. You open your store, wait for the popup, and click it. A panel in the corner finds every popup, banner and chat button that is open and checks each one: does focus move in, does Tab stay inside, does Escape close it and where does focus land afterwards, does the close button have a name and is it big enough to tap, is the popup announced to screen readers, are the fields labelled, is the text readable. A guided test has you press Tab and Escape yourself while it records where focus really went. The report is dated, says for each problem what good looks like and whose fix it is, and when the popup comes from a known app (Klaviyo, Privy, OneTrust, Cookiebot, Tidio and about thirty others) it writes the message to send to that app's support, since a store owner usually cannot edit the app's code. Check again after changing an app and it lists what was fixed and what is new. A practice shop with five sample popups, some built badly on purpose, shows all of this before you try your own store.

The idea had a headless browser that opens your store and triggers the popups itself, plus a weekly re-check service. I built the version that runs in your own browser instead: nothing is installed on the store, nothing is uploaded, and there is no bot protection to fight. The honest limitation is that it only checks popups that are open when you click the bookmark, and a web page cannot press real keys, so the automatic Tab and Escape tests are a simulation; the guided test, where you press the keys, is the one to trust. It also cannot look inside chat windows drawn in another company's frame, and it is test results, not a compliance certificate.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/popup-check/README.md) for more details on the code or try it at <https://popup-check.hintwise.org>

(Last update November 2026)

### [Accessibility Fleet Log](https://accessibility-fleet-log.hintwise.org)

A small web agency or a freelancer looks after thirty WordPress sites for local businesses: a bakery, a physiotherapy practice, a hardware store. Since the European Accessibility Act, more of those clients ask whether their site is accessible, and they want proof that someone is keeping an eye on it. The plugin many agencies used for this started pushing upsells and its own branding onto client dashboards, and the tools that track many separate sites at once are priced for large companies. Accessibility Fleet Log puts every client site on one screen. Once a month you run a free checker on each site, the axe browser extension, a bookmark the app gives you, pa11y or Lighthouse, and paste the results in. The log keeps the dates: when each problem was first found, when a later check showed it gone, and when one came back. From that it shows which sites need attention, which checks are overdue, and which problems turn up on several sites at once, usually one shared theme to fix. Each site gets a draft accessibility statement with EU or US wording, saved in dated versions, and each month a client report goes out under the agency's own name and color, ready to print as PDF.

The idea had a companion WordPress plugin on every client site and a hosted dashboard. I built the version that installs nothing: it runs in the browser, and only rule names, counts and page addresses are kept, never page content or visitor data. The statement is careful about what it claims. Any open problem makes it "partially conformant", and a clean automated check alone only says "not yet confirmed", because automated tools catch only some problems. The honest limitation is that it does not run checks for you: someone still has to run the checker each month, and the data lives in one browser unless you save the fleet file.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/accessibility-fleet-log/README.md) for more details on the code or try it at <https://accessibility-fleet-log.hintwise.org>

(Last update November 2026)

### [Misrepresentation Preflight](https://misrepresentation-preflight.hintwise.org)

A small online shop sells through Google Shopping, and one day Merchant Center suspends the account for "Misrepresentation". Google does not say what it found. The owner fixes the footer, rewrites a policy, asks for a review, and gets rejected again, and each rejection makes the next wait longer. The replies in the Shopify Community threads from this summer and autumn keep saying the same thing: many small inconsistencies had piled up across the store, the policies, the product feed and the business details in Merchant Center. Misrepresentation Preflight looks for exactly those. You type the store's address, optionally add the product feed and what you told Merchant Center, and it reads the pages a reviewer would open: contact, about, shipping, returns, terms, the FAQ and up to fifteen product pages. Then it compares them. Two different phone numbers, a personal Gmail next to the store address, the old brand name still in the theme settings, a FAQ that says 14-day returns while the policy says 30, an announcement bar with a different free-shipping minimum, a product page whose hidden product data still has last month's price, a feed pointing at a deleted product. Each finding names the page, quotes the sentence and says what to change, most important first. A dated re-check log shows what you fixed since the last check, which is what you want in hand before spending the next review request. The sample shop, a made-up candle store, shows all of this without needing a store of your own.

The idea had a crawler, a queue and a hosted database. I built it with one small server function that reads a single public page at a time and sends back only what it found, while the feed and the log stay in your browser. I ran it against several real Shopify and WooCommerce stores while building it, which caught a handful of false alarms. The honest limitation: it cannot tell you why Google suspended you. Some suspensions have causes no website check can see, and it reads wording with patterns, so an unusual sentence can be missed or misread.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/misrepresentation-preflight/README.md) for more details on the code or try it at <https://misrepresentation-preflight.hintwise.org>

(Last update November 2026)

### [Dossier Comment Reflector](https://dossier-comment-reflector.hintwise.org)

Promotion and tenure dossiers are moving away from average ratings and toward a reflection: a page or two on how student comments changed your teaching, with quotes, covering every year in rank. That means rereading hundreds of comments from a dozen course offerings, picking quotes that are fair rather than flattering, and connecting them to what you changed, usually in the same month everything else in the dossier is due. Dossier Comment Reflector does the sorting and counting. You upload the CSV exports from your evaluation system, or paste comments copied out of a PDF, tagged by course and term. It sorts every comment into the themes students actually write about (clarity, workload, exams, feedback, grading, availability and so on), reads each mention as praise or criticism, and shows each theme term by term. You record what you changed, in your own words, and the term it started, and it compares the comments before and after: in the sample, critical comments about exams drop from 73% to 13% after midterms were replaced by quizzes. Then it picks a balanced set of quotes, half praise and half criticism, with names replaced by [name], and drafts a reflection that fits your page limit, ready to edit and download for Word.

Nothing is uploaded and no AI reads the comments, which matters on campuses that restrict putting evaluations into AI tools. The original idea had Claude cluster the comments and write the draft. I built it on word lists and counting instead, so every number can be traced back to the comments behind it. The honest limitation is that word lists miss sarcasm and unusual phrasing, and a before-and-after difference is a count, not proof that the change caused it. The draft is a starting point; it still needs to sound like you.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/dossier-comment-reflector/README.md) for more details on the code or try it at <https://dossier-comment-reflector.hintwise.org>

(Last update November 2026)

### [Student Journey Check](https://student-journey-check.hintwise.org)

A yoga teacher or a small training academy sells courses from their own WordPress site with Tutor LMS. They update a plugin, the admin screen looks fine, and they move on. Then a student emails: the login page shows a critical error, the lesson video says "Error 153", the certificate page says "Nonce not matched". The Tutor LMS support forum had all of these between August and October 2026, and each owner found out from a student. Student Journey Check is the test student. You give it the site, the login of a student account you made for testing, and one course, and it walks the way a student would: log in, open the dashboard, the course, a lesson and its video, a quiz, a certificate, and the price a new customer sees. Each step comes back as works, look at this, or broken, in plain words, with what the page said and what to try next. You also get the email you would forward to whoever looks after your site. There is a demo tab with a pretend yoga academy where you can break things the way real updates broke real sites, a stuck welcome popup, a lost enrolment, a sale price left on, and watch the check catch them.

The idea had a headless browser running every day, screenshots and email alerts. I built the on-demand version: press the button after an update. The password is used for the login step and then forgotten, and nothing is stored. The honest limitation is that it reads pages the way the server sends them, without running their scripts, so a dead button or a video that fails only when it plays can slip past it.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/student-journey-check/README.md) for more details on the code or try it at <https://student-journey-check.hintwise.org>

(Last update November 2026)

### [ACR Draft](https://acr-draft.hintwise.org)

Before a university buys software, its purchasing office now asks for a VPAT: the accessibility report where the vendor goes through WCAG criterion by criterion and says how well the product meets each one. Small edtech companies stall here. They have no accessibility staff, and an agency charges a few hundred dollars per screen to audit and write the report. ACR Draft walks a small team through doing it themselves. You describe the product and answer twelve yes/no questions (any video? anything timed? can users pay or submit quiz answers?) that rule out criteria that cannot apply. You scan each key screen with the free axe-core checker, by pasting a snippet into the browser console on a signed-in screen, by running one command, or by pasting the page HTML, which the app scans itself. Then each of the 50 WCAG 2.1 A and AA criteria gets one plain sentence on what it asks, a short test you can do without training, what the scan found, and a place to record your result. Out comes the report in the VPAT 2.5 layout, as a Word file or HTML, with an evidence appendix. Save the project, and next release it shows you what got better or worse.

The part I care about is that it will not let you inflate the report. A clean scan never earns "Supports", because scanners miss most of what actually blocks people. Mark something as passing when the scan found failures and the report says "Partially Supports" and points at the screens. Every claim needs a note, and the report stays stamped DRAFT until every criterion has an answer. The original idea had a hosted crawler and Claude drafting the remarks. I built the browser-only core instead, so nothing is uploaded and the remarks come from your own notes. The honest limitation: it cannot do the manual testing for you. If you click through the guided tests without really trying them, the report will be wrong.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/acr-draft/README.md) for more details on the code or try it at <https://acr-draft.hintwise.org>

(Last update November 2026)

### [Consent Leak Watch](https://consent-leak-watch.hintwise.org)

The first one aimed squarely at small businesses. A shop owner installs a cookie banner, Complianz or CookieYes or Cookiebot, and assumes it works. Then a plugin updates and starts loading the Meta Pixel before anyone has clicked anything. In October 2026 exactly that happened with Meta for WooCommerce 3.7.6, and the vendor's advice was to downgrade. Consent Leak Watch is the check. You record two short visits to your shop in Chrome, one where you leave the banner alone and one where you click Reject all, and drop the two recordings in. It lists the advertising, analytics and video cookies and requests that fired when they should not have, reads the banner's own cookie to find the moment you clicked, and treats a Google Consent Mode hit sent with consent denied as a note rather than a leak. Then it tries to name the plugin: it follows Chrome's record of which script loaded which, back to a /wp-content/plugins/ folder, or finds the snippet in the page HTML and reads the id WordPress gave it. Save the check, drop it in again after the next round of updates, and it tells you which plugin changed version and now sits behind a new leak.

The idea was a hosted service that scans shops weekly with a headless browser and emails a diff. I built the free do-it-yourself core instead: everything runs in the browser and nothing is uploaded. The honest limitation is that it only knows what you recorded, so there is no automatic monitoring, and when a speed plugin like WP Rocket has combined the files, or the cookie is set by PHP on the server, it can say there is a leak but not which plugin caused it.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/consent-leak-watch/README.md) for more details on the code or try it at <https://consent-leak-watch.hintwise.org>

(Last update November 2026)

### [Modulo Bias Microscope](https://modulo-bias-microscope.hintwise.org)

Randomness bugs are the ones that pass every test. rng.next() % 6 always returns a number from 0 to 5, a shuffle always returns the same items in some order, and no unit test with a fixed seed will tell you that some answers are more likely than others. Modulo Bias Microscope makes the bias visible. Students paste a sampling function and say what distribution they meant: uniform integers, every permutation equally likely, or weighted outcomes. In exact mode the tool runs the function against a deliberately tiny random source, say 8 bits, once for every possible sequence of draws, and adds up the probabilities as exact fractions. So rng.next() % 6 comes back as 43/256 for 0 to 3 and 42/256 for 4 and 5, which a student can check by hand. Statistical mode draws a few hundred thousand times from a 32-bit source and runs a chi-square test. The two modes teach together: on 32 bits the modulo bias is about one part in a billion, the chi-square test happily passes it, and exact mode shows it is still there. A gallery has seven classic bugs, each with a fix: modulo bias, scaling a float, an off-by-one range, the naive shuffle, sorting with a random comparator, Fisher-Yates with a biased index, and rounded weights that fall off the end and return undefined.

Instructors turn whatever is in the editor into an exercise link, and the autograder grades exactly when it can and falls back to the chi-square test with a stated false-fail rate when it cannot. The idea suggested Python through Pyodide as well; I left it out, so it is JavaScript only. The honest limitation is that exact mode is exponential in the number of draws, so a shuffle of more than five or six items has to fall back to statistics, which can miss small biases.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/modulo-bias-microscope/README.md) for more details on the code or try it at <https://modulo-bias-microscope.hintwise.org>

(Last update November 2026)

### [GPU Parallel Puzzler](https://gpu-parallel-puzzler.hintwise.org)

Parallel programming is one of those skills students say they learned and then cannot use, because the cost of a bad kernel is invisible on a laptop. GPU Parallel Puzzler is twelve small puzzles on a simulated GPU. Students write kernels in a little CUDA-like language, pick the launch (how many blocks, how many threads each), and run them. The simulator executes every warp of 32 threads with the lanes that are actually active, so it can show exactly what happened: a branch on i % 2 that made every warp run both paths, threads reading memory in chunks so each warp touched eight times the segments it needed, a shared-memory tree whose threads queued up on the same bank, sixteen thousand atomics fighting over one counter. Every run gets stars against a reference solution, a GPU versus CPU estimate, a warp-by-warp trace with the lanes drawn as little cells, and a plain-language diagnosis that points at the line. A race detector catches the classic out[0] += 1 and the forgotten sync().

The suggested design used Claude for the hints. I did not need it: the simulator already knows why a kernel is slow, so the hints are computed from its counters and are the same every time. Students export their progress as a file and the instructor loads the files into a class table. The honest limitation is that the GPU is a teaching model with made-up costs and no caches, so the cycle counts are for comparing your own attempts, not for predicting a real card.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/gpu-parallel-puzzler/README.md) for more details on the code or try it at <https://gpu-parallel-puzzler.hintwise.org>

(Last update October 2026)

### [Tiny Brains League](https://tiny-brains-league.hintwise.org)

Students given a machine learning project tend to reach for a bigger model. Tiny Brains League takes that away. The task is to train the smallest neural network that can still play Connect Four well, with a hard cap of 5,000 weights. There is no search at play time: the network sees the board as 84 numbers and picks a column, and that is all it gets. Students can train in the browser, either by having the network copy one of the house bots or by evolving it, or train in Python with a small NumPy runtime that plays exactly like the browser one. A submission is just a JSON file of weights, so the ladder never runs anyone's code. There are three milestones: beat a random player, beat a scripted bot that wins when it can and blocks when it must, then climb the class ladder. The ladder is a round robin over fixed openings with each colour played, rated on an Elo scale, and a second board ranks Elo per thousand weights, so a small network that is nearly as good can win that one. A replay viewer shows the network's move probabilities at every turn and marks where it missed a win or a block, and every training run goes into a log that exports as the ablation table the write-up asks for.

The honest limitation is that there is no server. Brains, the run log and ladder results live in one browser, so the instructor runs the official ladder by loading every student's file into their own browser rather than students submitting to a shared site. The training is plain JavaScript too, so anything beyond a few thousand games belongs in Python. And a network this small still misses tactics a one-move check would catch: the best sample brain still takes just under half the points against the scripted bot.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/tiny-brains-league/README.md) for more details on the code or try it at <https://tiny-brains-league.hintwise.org>

(Last update October 2026)

### [Tamerlane Board](https://tamerlane-board.hintwise.org)

Chess has been rewritten many times. The queen used to move one square, and the bishop used to jump. Timur's chess, played in fourteenth-century Central Asia, is a good look at that history: an 11×10 board, giraffes, camels, war engines that leap two squares, and a citadel on each side where a losing king can run for a draw. Tamerlane Board lets you play it against an engine, and each piece has a short note on where it came from and what it turned into. The interesting part is underneath. No piece has its own code. Each one is a line of fairy-chess notation, so the giraffe is `F>R{3,}`: one diagonal step, then at least three squares straight out. The move generator, the move highlights and the engine all read that same line. That makes the piece lab possible. You type a new piece, watch the squares it reaches light up, drop blockers to see how it gets stopped, get a rough value in pawns, and then play it in Timur or ordinary chess. A balance test has the engine play itself a few times with your piece on one side to see whether it is too strong. A link shares the whole piece. It makes a good game-AI lecture demo too, since search, evaluation and move generation are all visible and none of them knows anything about chess in particular.

The honest limitation is that the engine is small and the rules are simplified. It searches five or six moves (counting both sides) in a second, which is enough to punish blunders but not to judge a new piece from six quick balance games. Some historical rules are left out: the king's one-time swap, the extra royal pieces, and the pawn of pawns' three-stage promotion. The idea also called for Claude to turn plain English into notation. That step became clickable examples and a syntax table, so nothing needs a server.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/tamerlane-board/README.md) for more details on the code or try it at <https://tamerlane-board.hintwise.org>

(Last update October 2026)

### [Poincaré Paint](https://poincare-paint.hintwise.org)

Most people's first picture of non-Euclidean geometry is one of Escher's Circle Limit prints, and most never find out what makes them work. Poincaré Paint lets you draw one. You pick a tiling such as {7,3} (seven-sided polygons, three at every corner, which only fits on a hyperbolic plane) and doodle inside the disk. Every stroke is copied into every tile at once, shrinking towards the rim, so a few squiggles turn into a pattern. Underneath, each stroke is folded into one small triangle and redrawn by Möbius maps, the transformations that preserve hyperbolic angles and distances. A geodesic brush shows that straight lines here are arcs meeting the rim at right angles. Dragging slides the whole plane, and whatever you grab glides through the middle while the rim never gets any closer, which shows why the disk has no centre. A measure tool gives hyperbolic distances and the angles of any triangle you click; the angle sum always comes out under 180°, and the shortfall is the triangle's area. Drawings export as SVG or as a link that carries the whole picture in the URL.

The honest limitation is speed on deep tilings. It draws with plain Canvas rather than WebGL, so a busy {7,3} picture with tiles drawn all the way to the rim takes tens of milliseconds a frame, and dragging can stutter on a weak phone unless you turn the detail down. Each stroke also gets a single width, so one long stroke does not taper along its length.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/poincare-paint/README.md) for more details on the code or try it at <https://poincare-paint.hintwise.org>

(Last update October 2026)

### [Data Structure City](https://data-structure-city.hintwise.org)

In CS2, students meet hash maps, B-trees and caches as static diagrams in a textbook, and "amortized O(1)" stays an abstract phrase. Data Structure City puts four data structures side by side: a hash map, a B-tree, a skip list and an LRU cache. All four take commands from one Redis-like console (SET, GET, DEL, EXPIRE, TICK, RANGE), so one command changes all four at once. Students see buckets fill until the table doubles and every entry moves, a full B-tree node split and push its middle key up, coin flips build skip-list towers, and the cache evict whatever was used least recently. Each structure has a cost meter showing the last operation, the running average and the worst case. Type FILL 16 and the hash map's worst insert is several times its average, which is what amortized cost means. RANGE is cheap for the two ordered structures and a full scan for the other two, and the meters show that as well. The LRU cache forgets on purpose, so a GET can miss in the cache while the other three find the key.

There are five guided tours that ask students to predict what will happen before each step runs. Instructors can write their own tours as JSON and share them as a link, with the whole tour stored in the URL, so nothing needs a server or an account. Everything works from the keyboard, and a text narration mode describes each structure in words for screen reader users. The honest limitation is that changes show up as highlights and short notes, not animation. Students see the tree before and after a split, not the keys sliding into place, and there is no 3D view like the Redis model that inspired the idea.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/data-structure-city/README.md) for more details on the code or try it at <https://data-structure-city.hintwise.org>

(Last update October 2026)

### [Leap Second Lab](https://leap-second-lab.hintwise.org)

Time is one of those topics where every programmer is sure they understand it until 23:59:60 shows up. Leap seconds are going away, which makes this a good moment to teach why they hurt. Leap Second Lab (the page calls itself 23:59:60) has four parts. A timeline puts TAI, UTC, GPS time, Unix time and UT1 on one chart since 1972, with a projection of how far UT1 drifts once leap seconds stop; you set the cutover date and how fast the Earth slows down. A clock simulator walks through one leap second with a stepping POSIX clock, a 24-hour smear, a 1,000-second smear and a monotonic clock, then replays a log from two servers with different clocks and counts the lines that come out in the wrong order and the replies logged before the requests that caused them. A test bench shows what JavaScript Date, Temporal, Python and Postgres actually do with leap-second inputs. These are recorded from real runs, not from documentation: Temporal quietly turns 23:59:60 into 23:59:59, and Postgres accepts 23:59:60 but rejects 23:59:60.5. Finally there are four bug-fix exercises (a timeout, a rate limiter, a billing duration, a log merge) with hidden tests that run a simulated leap second against the student's code.

The suggested design used Claude to explain each library result. I wrote those explanations once by hand instead, since the results do not change. The honest limitation is that the UT1 history is a schematic sawtooth rather than real IERS measurements, and the future drift is a two-knob model, so the timeline teaches the mechanism, not the actual Earth.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/leap-second-lab/README.md) for more details on the code or try it at <https://leap-second-lab.hintwise.org>

(Last update October 2026)

### [Pull the Pin](https://pull-the-pin.hintwise.org)

Computer organization courses teach how a working computer runs. Debugging a broken one teaches more, because you have to reason about every signal on the way from symptom to cause. Pull the Pin is a Ben Eater style 8-bit computer (program counter, RAM, instruction register, A and B registers, an adder, flags, an output register and a microcode ROM driving 16 control lines on a shared bus) simulated pin by pin, with one thing broken: a bus line stuck at 0, a lifted pin, two bus lines shorted together, a flipped bit in the microcode, or a dead chip. Students run test programs for free and see what the output display shows compared to a healthy board. Then they click pins and bus lines and spend a limited budget of probes capturing waveforms on a logic analyzer, and finally name the fault. As they measure, the page lists every one of the 3,810 possible single faults that still fits what they have seen, and shows when probing has stopped helping and only a new test program will tell the remaining suspects apart. That is the lesson I care about: a diagnosis is only as good as the tests that exercise the broken path. There is also a sandbox with every signal visible and the faulty waveforms drawn over the healthy ones, and an instructor page that makes challenge links.

The suggested design had Claude give Socratic hints. This version computes the hint instead: it picks the probe that would rule out the most remaining faults, using only what the student has already measured. The honest limitation is that each module is one idealized chip with cycle-level timing, not the real 74LS parts with propagation delays and glitches, and it only models one fault at a time, so it teaches diagnosis by elimination rather than what a real breadboard feels like.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/pull-the-pin/README.md) for more details on the code or try it at <https://pull-the-pin.hintwise.org>

(Last update October 2026)

### [Pluck Lab](https://pluck-lab.hintwise.org)

Karplus-Strong is my favourite algorithm to show students who think signal processing is not for them. Fill a queue with random noise, keep taking a sample off the front, average it with the one before, and put the result on the back. That is about twenty lines of code, and it sounds like a guitar string. Pluck Lab makes it playable. The home and bottom rows of the keyboard pick chords, H and J strum down and up, and every note is synthesized live as you play, with no recorded samples anywhere. The point is what is on screen: the delay line of the string you are watching, the strength of each of its harmonics, and the sound coming out, all of which you can slow down to one sample per frame while you talk. You can watch the jagged noise smooth out trip by trip and the high harmonics die first, which is the whole trick. Seven lecture scenes each set up one idea with buttons that play the example: why pitch is out of tune without a fractional-delay fix (and badly so at 8 kHz), why higher notes die faster, where you pick the string, and why a strum is nothing more than six plucks a few milliseconds apart. The last scene hands the loop filter to the students as a few lines of JavaScript that they can rewrite and hear immediately.

The suggested design used Claude to explain a student's edited filter in plain language. This version measures the filter instead: it checks whether it is linear, runs test tones through it to get its gain and delay at each frequency, and turns that into sentences such as "low-pass, the A string will ring for about 9 seconds" or "unstable, it keeps more than it started with every trip", all in the browser. The honest limitation is that it is the textbook model, with no guitar body, no string stiffness and no bends, so it sounds like a plucked string rather than a good recorded guitar, and the student's filter code runs in their own browser tab with no sandbox.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/pluck-lab/README.md) for more details on the code or try it at <https://pluck-lab.hintwise.org>

(Last update October 2026)

### [Study Buddy Matchmaker](https://study-buddy-matchmaker.hintwise.org)

When I tell students to form study groups, friends sit with friends, and two people who are both lost on graphs end up spending an hour being lost together. Study Buddy Matchmaker uses the gradebook instead. Upload a CSV export with one column per quiz question or homework problem, tag each column with its topic (it reads headers like `Q3 [recursion] /5`, and anything it guesses wrong can be fixed in a table), and it works out how much of each topic every student has mastered, counting only the work they attempted, so a missed quiz is not a zero. Then it pairs students so that each one is strong in something the other is still learning: someone who is good at recursion but shaky on graphs gets matched with someone who is the reverse. Every group gets a short agenda saying who leads which topic, with a link for each, plus the topics nobody in the group is strong in yet, which belong in office hours. Every student gets a printable card with who they are meeting, what they lead, what they get help with, and their own standing per topic. The card never shows a groupmate's scores, so I can hand them out without anyone seeing anyone else's weak spots.

The suggested design used Claude to cluster students and write the agendas, with a Flask and Supabase backend. This version does it all with arithmetic in the browser, so the gradebook never leaves my laptop: the pairing is a maximum-weight matching, exact for classes up to 20 and very close to the best above that, with an option to keep particular students apart. The honest limitation is that the match score treats a gap in quiz scores as teaching value. It knows nothing about who gets along, who can actually explain, or who is free on Tuesday afternoons, so the pairs are a starting point I still look over.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/study-buddy-matchmaker/README.md) for more details on the code or try it at <https://study-buddy-matchmaker.hintwise.org>

(Last update October 2026)

### [Net Units](https://net-units.hintwise.org)

Students now hand in code that works but is twice as long as it needs to be, often because an AI wrote it, and "this is bloated" is a hard comment to defend. Net Units puts a number on it. Upload the starter code and a set of solutions (student submissions, my reference, AI baselines) and it counts how much each one added in coding units rather than lines: every name, keyword, literal and operator counts one, while brackets, commas, comments and blank lines count nothing, and units on deleted lines are subtracted. Cramming does not help. In the bundled sample a student squeezed their answer onto four lines and still comes out larger than my reference. Each solution lands on a scatter of size against tests passed, with marker size showing how many new branches it added or how much of it is copy-paste, and clicking one opens a side-by-side diff with every counted unit highlighted and a per-function breakdown. Then comes my favourite part, a "guess the author" round: the solutions get shuffled codenames, the class votes on which ones an AI wrote, and I reveal the answer and export an annotation sheet so sections can argue about where the extra code earned its keep.

The idea came from the Parsimony benchmark, which ranks AI models by how much code they add to fix bugs. The suggested design used tree-sitter, a Flask backend and Claude-generated baselines; this version is a hand-written lexer for Python, JavaScript, Java and C++ that runs entirely in the browser, so student code never leaves the room. The honest limitation is that the three AI baselines in the sample were written by hand to show terse, balanced and defensive styles, so they are not real model output; for a real guessing round you upload your own. It also does not run the code, so you type in how many tests each solution passed.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/net-units/README.md) for more details on the code or try it at <https://net-units.hintwise.org>

(Last update October 2026)

### [Tetromino Arcade](https://tetromino-arcade.hintwise.org)

Every one of these projects so far came off the daily ideas list. This one I just asked for: make a Tetris game, and add lots of features. What came back is a falling-block game that plays the way modern versions do. Pieces rotate with the Super Rotation System, so they kick off walls and slide into tight slots, they come from a shuffled bag of seven so you never wait forever for a long piece, and there is hold, a ghost piece, a short lock delay you can stretch by moving, and proper scoring for T-spins, back-to-back Tetrises, combos and perfect clears. There are seven modes: Marathon, a 40-line Sprint, two-minute Ultra, Dig through ten rows of garbage, Master where pieces land instantly, an endless Zen mode, and Versus against a CPU that you bury in garbage rows by clearing lines. A Daily Sprint gives everyone the same pieces for the day. Keys, auto-repeat speed and soft drop are all adjustable, gamepads work, and on a phone you get buttons and swipe controls. Every game is recorded as the random seed plus each key press, so your best run in each mode can be watched back exactly, at up to four times speed, or downloaded as a tiny file.

The CPU is not an LLM. It tries every rotation and column for its current and held piece and scores each resulting board on height, holes, wells and how ragged the surface is, using the weights published for the El-Tetris bot, and the difficulty setting decides how fast it moves and how often it picks a worse spot on purpose. The honest limitation is that it only ever drops pieces straight down from above, so it never tucks a piece under an overhang or sets up a T-spin, and a player who can T-spin will beat even the Insane setting. Records are kept in your browser only, so the daily challenge has no shared leaderboard.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/tetromino-arcade/README.md) for more details on the code or try it at <https://tetromino-arcade.hintwise.org>

(Last update October 2026)

### [Lockstep Lab](https://lockstep-lab.hintwise.org)

Real-time strategy games like Total Annihilation kept thousands of units in sync over a modem by sending only the players' clicks and running the exact same simulation on every machine. That only works if the simulation is perfectly deterministic, and determinism is very hard to teach from slides. Lockstep Lab runs a tiny RTS on two to four simulated clients side by side, connected by a fake network where you set the latency, jitter, packet loss and reordering. Every confirmed tick each client hashes its world, and a strip of green bars shows the hashes agreeing. Then switch on one source of nondeterminism: floats on two different platforms, a random number generator seeded from each machine's clock, iterating a Map in the order the units happened to be inserted, or advancing physics by the measured frame time on a 60 Hz and a 144 Hz machine. The bars turn red, the ghost of client A's units drifts away from client B's, and a table names the first unit and field that differed, down to the bit pattern. My favourite preset is "floats on identical machines", which stays in sync: floats are deterministic, platforms are not. A second view compares input-delay lockstep with GGPO-style rollback over input delays 0 to 8 on the same network, plotting input lag against stalls for one and re-simulation cost for the other, and five autograded exercises hand students a broken step function to fix until two simulated machines agree for 10,000 ticks.

Everything runs in the browser with no backend, and a test checks that rollback, over a 200 ms network losing 15% of its packets, confirms exactly the same states as lockstep. The honest limitation is that the platform differences are simulated and exaggerated. JavaScript arithmetic is identical on every engine, so the lab invents a second machine that keeps extra precision and uses a sloppier sine, and the float preset diverges within the first ticks rather than after the minutes or hours it takes in a real game.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/lockstep-lab/README.md) for more details on the code or try it at <https://lockstep-lab.hintwise.org>

(Last update October 2026)

### [Edit Graph Lab](https://edit-graph-lab.hintwise.org)

Students run `diff` and `git diff` every day and almost none of them know it is a shortest-path search. Edit Graph Lab draws the picture. Type two texts, by line or by character, and you get the edit graph: a grid with the old text across the top and the new text down the side, a step right for every deletion, a step down for every insertion, and a free diagonal wherever the two texts share a token. Press play and Myers' 1986 algorithm spreads across it one edit at a time, each furthest-reaching path in its own colour, while the V array fills in beside the grid as the triangle from the paper, with a sentence per diagonal saying where each number came from. When the search reaches the corner the path turns into a unified diff, and hovering a hunk lights up its stretch of the path. A second view runs the textbook LCS table, Myers, patience and histogram diff on the same input and outlines where they disagree, and an exercise generator writes questions (predict the edit distance, fill in V[k] after step d, which of these two diffs did patience produce, how many hunks will `diff -U1` print) with answers from the code, exported as Markdown or as a QTI file for Canvas.

The examples are the classic traps: the paper's ABCABBA against CBABAC, kitten and sitting (5 edits, not 3, because diff has no substitution), Bram Cohen's frobnitz, two swapped functions, and an inserted function whose braces can slide. Writing the notes for them taught me something: my straightforward Myers produced clean diffs on cases the blog posts use to show Myers at its worst, and it was the LCS table that interleaved the functions. So each note says what these implementations actually do, and a test checks the claims. The honest limitation is that this is raw algorithm output. Real git runs a clean-up pass afterwards that slides hunks to blank lines, and its Myers searches from both ends at once, so on the same input `git diff` can read better than what the lab shows.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/edit-graph-lab/README.md) for more details on the code or try it at <https://edit-graph-lab.hintwise.org>

(Last update October 2026)

### [Cache Miss Theater](https://cache-miss-theater.hintwise.org)

Every architecture course says loop order matters, shows the matrix multiply with the loops swapped, and asks students to take the speedup on faith. Cache Miss Theater makes the cache visible. Write a small C loop nest (arrays, `#define` constants, `for` loops, `min()` bounds for blocking) and it produces the exact address of every array access, then runs that trace through a cache you set up: size, line size, associativity, LRU, FIFO or random replacement, and the write policies. Every miss is labelled compulsory, capacity or conflict, by quietly running an infinite cache and a fully associative cache of the same size alongside the real one. Press play and watch lines land in their sets, labelled `B[14][0..3]`, and get evicted, while a map of each array shows which elements are in the cache right now. Put two kernels side by side (row order against column order, ijk against ikj, naive transpose against blocked), sweep a block size or the cache size and get the miss-rate curve, or generate exam questions whose answers come from the simulator, exported as Markdown or as a QTI file for Canvas.

The presets are the classic lectures: the 8 KB array summed by rows misses 25% of the time and by columns 100%, two float arrays exactly a cache size apart in a direct-mapped cache knock each other out on every access until you pad one by a line, and blocking a 24 by 24 matrix multiply for a 1 KB cache drops the misses from 3,744 to 1,008. The idea asked for an analyser of affine loops; I wrote a small interpreter instead, which handles `min()` bounds and branches for free. The honest limitation is that it is one level of data cache with a fixed order for the reads in a statement, and array contents are not simulated, so no pointers, no `A[B[i]]`, and no compiler that keeps `C[i][j]` in a register.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/cache-miss-theater/README.md) for more details on the code or try it at <https://cache-miss-theater.hintwise.org>

(Last update October 2026)

### [Assignment Stress Test](https://assignment-stress-test.hintwise.org)

Every teaching center checklist now says "test your assignment with AI before you give it out", and almost nobody does, because doing it properly means pasting the assignment into several models, trying it the way a lazy student would and the way a careful one would, and then grading every reply against your own rubric. Assignment Stress Test does that evening of work in a few minutes. Paste the assignment and the rubric, and each Claude model makes three attempts: the assignment pasted as is, a request that includes the rubric and asks for full marks, and a three-turn conversation that plans against the rubric, writes, then checks and revises. For programming work your own pytest suite runs in the browser (Pyodide in a worker, with a time limit for the inevitable infinite loop), and the rest of the rubric is scored by a judge model reading your rubric. The report is a grid of scores by model and prompt style plus a verdict per rubric row: AI meets it, AI gets partway, or it holds up. Runs are kept term over term, so you can edit the assignment, re-test, see what changed, and spot the assignments that have aged badly as the models improved. Instructors bring their own API key, which goes straight from the browser to Anthropic, or paste replies from ChatGPT or Gemini by hand.

The bundled demo is real replies, not made up. On a CS1 run-length-encoding lab, every model passed all ten tests on the first lazy paste; the only row that held up was the reflection on a bug the student hit. On a policy memo that has to answer a classmate's argument from an October 14 debate, no model could fake the debate, and Haiku more than once politely declined to write graded work at all. The honest limitation is that the scores are a lower bound: three prompt styles and one pass of a judge that can itself be wrong, so a low score is not proof an assignment is AI-proof.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/assignment-stress-test/README.md) for more details on the code or try it at <https://assignment-stress-test.hintwise.org>

(Last update October 2026)

### [Fork Count](https://fork-count.hintwise.org)

Every operating systems exam has the question: here are five lines of C with `fork()` in a loop and a `printf` at the bottom, how many times is hello printed, and which of these outputs could you see? Students guess, and the honest answer depends on things they have not been taught to track: which process exists when, what `wait()` forces to happen first, and whether text still sitting in the stdio buffer gets copied into the child. Fork Count answers it exhaustively. Paste a snippet and a small interpreter runs every process, draws the process tree, and lists every output any schedule could produce, with a switch for where stdout goes (a terminal is line-buffered, a pipe is not, which is why `printf("hello "); fork();` prints hello twice). Type an output you think is possible and it either shows a schedule that prints it or says why none can: "parent cannot come next: pid 1000 is blocked in wait() at line 12 until one of its children exits, and pid 1001 still has to print child". You can step one schedule at a time and watch processes go runnable, blocked, zombie and orphan, and a generator writes new exam questions whose answers are checked against every schedule, exported as Markdown or as a QTI file for Canvas.

The trick that keeps it small is that each process is deterministic once you know which way each fork went, so the interpreter just reruns `main()` along that path, and the only real choice left is which process writes next. Sixteen identical processes would be millions of states, so states whose processes have the same future are treated as one, and a test checks the shortcut against brute force. The honest limitation is the C subset: one `main()`, no pointers, pipes, signals or threads, `exec` is a stub, and pids are one consistent numbering rather than whatever the kernel would hand out.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/fork-count/README.md) for more details on the code or try it at <https://fork-count.hintwise.org>

(Last update October 2026)

### [Brocot Gear Finder](https://brocot-gear-finder.hintwise.org)

Gears have whole numbers of teeth, so a clockmaker who needs the hour hand to turn once for every 12 turns of the minute hand is fine, but one who needs a sidereal day, a lunar month or a year is stuck approximating. In the 1860s Achille Brocot, a Paris clockmaker, attacked this with hand-built tables that turn out to be the Stern-Brocot tree, the same tree CS students meet as a way to enumerate the rationals. Brocot Gear Finder is that problem as a toy. Type a target (`12`, `24*60`, `365.2422/366.2422`), set the tooth range and up to three stages, and it lists the most accurate compound gear trains with the error in parts per million and as a clock that gains or loses so many seconds a day. The trick is that a ratio N/D is buildable in k stages exactly when both N and D are products of k tooth counts in range, so the search marks every such product once and tests the numerators nearest each possible denominator; sidereal time with 8 to 120 teeth comes out at 2.3 parts per billion in three stages, about a fifth of a millisecond a day. A second panel shows the continued fraction, the path down the Stern-Brocot tree and which convergents you can actually build, which is Brocot's point: the best fraction usually has a prime factor no gear can carry, and a slightly worse neighbour that factors into small numbers wins. The chosen train turns on screen with involute teeth phased so they really mesh, a dial shows the hand drifting from where it should be over a million turns, and you can download the gears as an SVG for a laser cutter or share the design as a link.

The idea suggested walking the tree to find candidates; I show the tree for understanding but the trains come from the exhaustive search, since the tree tells you which fractions are good, not which ones you can cut. The honest limitation is that the layout is a schematic: it does not check that a big wheel clears a neighbouring axle or that small pinions would be undercut, and it stops at three stages.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/brocot-gear-finder/README.md) for more details on the code or try it at <https://brocot-gear-finder.hintwise.org>

(Last update October 2026)

### [Letter Ledger](https://letter-ledger.hintwise.org)

Every fall the letter requests arrive by email: "can you write me a letter?", no deadline, no CV, and often a student I need a minute to place. Plenty of faculty now refuse unless they remember the student, and deadlines slip because everything lives in the inbox. Letter Ledger is the small tool I wanted. You set your policy once (three weeks' notice, at most eight programs, a B+ or better in one of my courses, CV and statement required, a question or two) and get a personal link. The student fills in one form: each program with its letter deadline and how the letter is submitted, the courses they took with you, their documents, their answers, and a FERPA release they sign by typing their name. The release names the records, the purpose and the programs, records whether they waived the right to read the letter, and is kept word for word with a hash, so an edit after signing shows up. The form warns them about short notice before they send it. Out comes one file, encrypted in their browser to a key only your browser holds, which they email to you. You drop the files on a dashboard that sorts every letter by deadline, flags the overdue and the due-this-week, exports calendar reminders, and writes the "yes, I will write this" or "submitted on Nov 20" email for your mail app. During the term you jot `Maya Okafor: great question on hashing #oh`, and when Maya's request arrives months later the notes are waiting. The fact outline pulls it all into a five-paragraph skeleton per program and leaves grades out when the release does not cover them.

The idea called for Supabase, Resend, Stripe and Claude for drafting; I kept it entirely in the browser instead, so no server ever holds a student's CV, grades or my notes, and the outline only repeats facts someone recorded rather than writing prose. The honest limitations come with that choice: a typed name is a signature but not proof of identity, everything lives in one browser until you download the (encrypted) backup, and if you lose the key, files sent to your old link cannot be opened.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/letter-ledger/README.md) for more details on the code or try it at <https://letter-ledger.hintwise.org>

(Last update October 2026)

### [Diagram Layout Engine](https://diagram-layout-engine.hintwise.org)

Mermaid made it normal to keep diagrams as text, and the standard complaint is that anything past a dozen boxes turns into spaghetti, with no easy way to see what changed between two versions. The idea was a five-week assignment: have students write the layout engine themselves. Diagram Layout Engine is my reference solution. A hand-written recursive-descent parser reads a subset of Mermaid flowchart syntax (14 node shapes, labelled links, chains, nested subgraphs with their own direction, `classDef` and `linkStyle`) and points at the line and column of the first mistake. Then the classic Sugiyama pipeline runs from scratch, with no Mermaid, dagre or ELK underneath: break cycles with a greedy feedback arc set, assign layers with network simplex, add dummy nodes for long edges, sweep the layers with barycenter or median ordering plus transposition to cut crossings, place nodes with Brandes-Köpf, and route edges as splines or orthogonal lines. The Pipeline tab steps through every stage on your own diagram, so you can watch the crossing count drop sweep by sweep. The Diff tab lays two versions out as one graph, so nothing moves and the additions, removals and changes light up. Ten examples, six themes that restyle without a new layout, SVG and PNG export, and share links.

The part that surprised me was the benchmark: 50 seeded graphs and five pipeline configurations, ranked on crossings, area, edge length and bends. Median ordering, the textbook choice, lost to plain barycenter on crossings, so barycenter became the default, and no configuration wins everywhere. The honest limitation is subgraphs. Each one is laid out on its own and dropped into its parent as a fixed box, which keeps its direction but means the parent cannot interleave its nodes with outside ones, so a heavily connected subgraph comes out wider than dagre or ELK would draw it, and edges into it need extra bends.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/diagram-layout-engine/README.md) for more details on the code or try it at <https://diagram-layout-engine.hintwise.org>

(Last update October 2026)

### [Code Viva](https://code-viva.hintwise.org)

Students now hand in polished code they cannot explain, and the fix everyone agrees on, a short oral defense, costs about 30 hours of TA time for a 36-student class. Code Viva is my attempt at a cheaper version. You upload a Gradescope or Canvas export, or point it at a GitHub Classroom assignment, and it reads each student's code and commit history and writes 4 to 6 questions about *their* submission: "`_sort` calls itself on line 56; what is the base case, and why does every call get closer to it?", "line 27 of `remove` checks `if cur is None`; what breaks if you delete it?", "what does `pv` hold, and what would be a clearer name?", and, when 99% of the code arrived in one commit at 2:47 am, "walk me through how you developed this". Each student gets a personal link to a timed text session, with extended time for accommodations and up to two follow-ups when an answer is vague, each aimed at what the answer left out. They send back a response code, and the review page shows each transcript with a proposed 0 to 3 score per question, the exact sentences the score rests on, and a flag queue (low scores, pasted answers, an unexplained commit, leaving the window) so TAs only talk to the few students who need it. Nothing is final until the instructor approves it, and the whole thing runs in the browser: the questions travel in the link's fragment and no server ever sees a submission.

The idea called for Claude to write and grade the questions; I used deterministic templates over a small source analyser and a keyword rubric instead, so it costs nothing and cannot invent code that is not there. The honest limitation is that keyword scoring rewards vocabulary: a student who knows the words "base case" but not their own code can still pick up a point or two, which is why scores are proposals and the full transcript is always shown. Response codes are also not signed, so a determined student could edit their own paste counts.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/code-viva/README.md) for more details on the code or try it at <https://code-viva.hintwise.org>

(Last update October 2026)

### [Outguess Me](https://outguess-me.hintwise.org)

Ask a room to type a random sequence of two keys and almost everyone produces something a few lines of code can predict. Scott Aaronson has a classic demo of this, and Outguess Me is my version of it. You press F or J as unpredictably as you can for 50, 100 or 200 presses. Before each press the oracle makes its guess and shows you the SHA-256 hash of that guess plus a random nonce, so it is locked in before you choose. After the press it reveals the guess and the nonce and the page checks the hash, which means you can confirm it never peeked. Easy mode is Aaronson's original: a table of what you pressed after each run of five, falling back to shorter runs when a pattern is new. Hard mode runs six of these tables with different memory lengths and shifts weight toward whichever one is currently reading you, so changing strategy halfway helps for a few presses and then stops helping. A live chart plots the oracle's hit rate against the band a coin-flipping guesser would stay inside. When the game ends you get the breakdown: a confidence interval and a p-value against a coin, the six-press table that beat you, your run lengths next to a fair coin's, your alternation rate (people switch far too often), and bits per press measured by an adaptive compressor, where anything under 1.00 means your "random" sequence compresses. You can also paste any two-symbol string, say one a chatbot generated, or run the oracle on 200 real coin flips as a control. My scripted human-ish player, who switches keys 70% of the time, lost 34 to 16.

The idea asked for React, Tailwind and Recharts; this is plain TypeScript and SVG, about 22 KB of JavaScript, with share links that carry the presses and recompute the score when opened, so a link cannot brag beyond what its sequence earns. The honest limitation is that the commitment only proves the page is honest, not the player: oracle and player run in the same browser tab, so anyone who opens the developer tools can see the next guess. A 50-press game is also short enough that a coin's band runs from about 36% to 64%, so a short game's verdict is often "can't tell yet".

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/outguess-me/README.md) for more details on the code or try it at <https://outguess-me.hintwise.org>

(Last update October 2026)

### [Program Alarm 1202](https://program-alarm-1202.hintwise.org)

Margaret Hamilton died this week, and the obituaries all retold the 1202 alarms on Apollo 11 in a sentence: the computer was overloaded and her software coped. Program Alarm 1202 lets you watch it cope. You fly the last kilometre and a half of a lunar descent while a slider stands in for the mis-set rendezvous radar switch, stealing CPU cycles nobody budgeted for. A small Executive runs the real mix in miniature (landing guidance, radar processing, telemetry, the DSKY refresh and the crew's Verb 16 Noun 68 monitor) with priorities and the real fixed pools of 7 core sets and 5 VAC areas, all drawn as slots coloured by the job holding them. At 15% steal with the monitor on, the low-priority display jobs starve, keep holding their slots, and about sixteen seconds in a new request finds nothing free and 1202 fires; no script decides when. The restart then flushes everything, re-establishes only the restart-protected jobs at their last completed phase, and guidance carries on. My run lands with five alarms, the same number Apollo 11 had, which I did not tune for and was pleased to see. Turn the monitor off and the same steal fits; push to 20% and the VAC pool runs out first, so you get 1201 instead. A compare tab replays the same load on an Executive that halts on overflow (abort at the first alarm) and on a naive round-robin scheduler (guidance misses its deadlines and the lander comes down hard), with a sweep across every steal level, and an Apollo 11 tab lines the model up against the real transcript.

The idea asked for React, Tailwind and a canvas descent view; this is plain TypeScript and canvas, 27 KB of JavaScript. The honest limitation is that the numbers are invented. The job sizes are chosen to reproduce the real load level and the way the pools drained, not measured from the Luminary code, the descent is vertical only, and the model is kinder to the AGC than reality: the protected jobs fit even at the 30% maximum steal, so guidance never misses a deadline under the AGC Executive.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/program-alarm-1202/README.md) for more details on the code or try it at <https://program-alarm-1202.hintwise.org>

(Last update October 2026)

### [Heap Arena Replay](https://heap-arena-replay.hintwise.org)

Every systems course teaches malloc with one static box-and-arrow figure, and then students spend a week of the malloc lab staring at a segfault with no picture at all. Heap Arena Replay is the picture, one operation at a time. You paste a trace (the malloc-lab format works as is, or `p0 = malloc(24)` lines) or generate a seeded one, and the page replays it on a word-accurate heap in the CS:APP style: header and footer boundary tags, a prologue block, an epilogue header, alignment padding drawn to the byte, and for explicit and segregated free lists the pred and succ pointers sitting in the first two payload words of each free block, with arcs following the list from its head. Each step outlines the blocks the search examined, the one it returned, the split remainder and the merged region, and a sentence explains the adjusted size, why first-fit or best-fit or next-fit picked that block, and which of the four coalescing cases a free hit. The policy can be switched partway through with every block left in place, a compare tab replays the same trace under eight policies with utilization, fragmentation and blocks-examined charts, and the presets are built to make a point: two holes where first-fit fails and best-fit does not, a rover that walks past a hole, alternating frees that leave 208 free bytes and no room for 72. The part instructors will use is the quiz generator. It picks a point in the trace and asks which address the next malloc returns, how many blocks merge on this free, how many padding bytes the block carries, and so on, with every answer read off the simulator, exports Markdown or a Canvas QTI zip, and a diff tab takes a student allocator's own trace with addresses and reports the first op where it leaves the reference, plus misaligned, overlapping and out-of-bounds blocks that are wrong under any policy.

The idea asked for React, Tailwind, Recharts and Supabase; this is plain TypeScript and SVG with share links in the URL, and the QTI zip is written by sixty lines of my own zip code rather than a dependency. The honest limitation is that the arena is fixed. A real allocator grows the heap with sbrk, so the malloc-lab utilization score is not reproduced; here a request that does not fit simply returns NULL, which is what the fragmentation demos are built around but not what a grader measures. The diff mode also only knows the addresses a student's allocator printed, so it can draw where their blocks claim to be but not their headers or free lists, and the QTI export has been checked against Canvas's own format rather than by importing into a live course.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/heap-arena-replay/README.md) for more details on the code or try it at <https://heap-arena-replay.hintwise.org>

(Last update October 2026)

### [Bombe Bench](https://bombe-bench.hintwise.org)

Every Enigma simulator lets you encrypt. Almost none let you do what Bletchley Park actually did, which was break it. Bombe Bench starts with the machine: three of the five rotors, a reflector, ring settings, up to thirteen plugboard leads, and the double step of the middle rotor that the textbooks get wrong as often as not. Type a letter and the current is drawn through the plugboard, the three rotors, the reflector and back, with the full wiring faint behind it, and a slider replays any keypress. The cycle structure of each rotor and of the whole stack is printed underneath, because the fact that the machine is always thirteen swapped pairs (so no letter ever becomes itself) is the crack the attack uses. Then you switch to the Attack tab. Paste an intercept, type a crib like WETTERVORHERSAGE, and slide it: every offset where a letter would encrypt to itself goes red. The surviving offset becomes a menu, a little graph with one edge per crib position, and the loops in it light up in colour. Press Run and a Web Worker tries all 60 rotor orders and 17,576 positions, following each loop around the composed scramblers (Turing's test) and then flooding the implications through Welchman's diagonal board, with a running count of positions rejected. A million positions take about a second, and what comes out is a short table of stops with the plugs each one implies and a checking-machine verdict. A tracer lets you pick any position and watch one hypothesis spread until the test register lights twice, with the diagonal board switchable off so you can see why loops mattered so much before Welchman. Instructors generate challenges from a bank of stereotyped WWII traffic and hand out a link; the page grades the decryption letter by letter.

The idea asked for React and Tailwind; this is plain TypeScript and SVG, and it builds in half a second. The honest limitation is the one the real Bombe had: it assumes the middle rotor does not step during the crib, and it reports positions with the ring settings at A. The challenge generator guarantees the first condition, but a "hard" challenge with random rings decrypts correctly through the crib and then drifts after the first turnover, and sorting out the ring setting is left to the student with no help beyond a hint. The checking machine is also just a consistency check on the implied plugs, not a model of the historical one.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/bombe-bench/README.md) for more details on the code or try it at <https://bombe-bench.hintwise.org>

(Last update October 2026)

### [State Space Atlas](https://state-space-atlas.hintwise.org)

Search algorithms get taught on toy grids, and students never see the shape of the space being searched. State Space Atlas draws the whole thing. Pick a puzzle (Towers of Hanoi, the 8-puzzle and its smaller cousins, the classic Klotski, a couple of Rush Hour boards, or your own JSON definition) and a Web Worker enumerates every reachable state: 181,440 for the 8-puzzle, 13,011 for Klotski once identical pieces and mirror images are merged. Each state becomes a dot in the column of its distance from the start, so the silhouette of the drawing is the frontier size at every depth and "exponential growth" is something you can point at. Then press Play. BFS floods the columns one at a time, DFS threads a thin line, iterative deepening re-sweeps the shallow states round after round, greedy darts, and A* carves a narrow channel toward the goal, with live counts of expanded states, frontier size and peak memory, and a table that keeps every run on the same atlas side by side. The part I like most is the heuristic editor. You type the body of a JavaScript function, and because the atlas already knows the true distance of every state, it checks admissibility and consistency on all of them, reports the worst overestimate, and paints the offending states red. The presets include one heuristic that is inadmissible on purpose and one for Hanoi that is admissible but not consistent, which is a distinction most students only meet as a sentence in a textbook. Instructors can export a puzzle and an expansion target as a link and ask students to beat it.

The idea called for WebGL and a graph library; this is a single 2D canvas with edges cached in an offscreen bitmap, and it draws the 8-puzzle in a few milliseconds. The honest limitation is the cap of 400,000 states, which keeps the 15-puzzle and bigger block boards out of reach, and the layout only has two shapes, layered and radial, so a dot's horizontal position tells you its depth and nothing else. Heuristics also run on the main thread, so a slow one on the 8-puzzle freezes the page for a couple of seconds while it checks.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/state-space-atlas/README.md) for more details on the code or try it at <https://state-space-atlas.hintwise.org>

(Last update October 2026)

### [Reverse Minesweeper Studio](https://reverse-minesweeper-studio.hintwise.org)

Minesweeper's worst moment is the forced guess: you have done everything right and the last two cells are a coin flip. Reverse Minesweeper Studio turns the game around. You paint a picture with mines (a heart, your initials, a logo), choose the safe cell a player opens first, and a solver plays the board from that opening using only logic. It climbs the same ladder a good player does: single numbers first, then two overlapping numbers compared against each other, then every possible mine layout around a region, and finally the total number of mines left, which is the only thing that clears the inside of a walled box. If it finishes, the board is certified guess-free and gets a difficulty rating from the hardest step it needed. If it gets stuck, the cells where a player would have to gamble turn amber, two mine layouts that both fit every visible number can be flipped back and forth, and a background search tries toggling each nearby cell and lists the smallest edits that fix it. A slider replays the deduction one step at a time, which makes it a decent first lesson in constraint satisfaction. A finished board travels in the link itself, and the friend who opens it plays to uncover your drawing.

The idea suggested React and Tailwind; this is plain TypeScript and a single canvas so a 40 by 40 board stays smooth while you drag. The honest limitation is that the fix search only tries one-cell edits near the trouble. Some boards need two coordinated changes, and then the list offers the edit that gets furthest and you fix it one step at a time. The difficulty meter is also coarse: it reports the hardest kind of reasoning needed, not how long a person will take, so a board with one pairwise step rates the same as one with fifty.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/reverse-minesweeper-studio/README.md) for more details on the code or try it at <https://reverse-minesweeper-studio.hintwise.org>

(Last update October 2026)

### [Elevator Algorithm Lab](https://elevator-algorithm-lab.hintwise.org)

Operating systems courses teach disk scheduling as lists of cylinder numbers: FCFS, SSTF, SCAN, LOOK, and the students dutifully add up head movement without ever feeling why starvation matters. Elevator Algorithm Lab makes the same algorithms physical. A policy is one JavaScript function, `dispatch(car, state)`, that sees the car, the other cars and the people waiting on each floor, and returns the next floor to go to. Run it and an animated building plays the trace: cars climb, doors open, orange dots pile up on floors nobody is serving. Each run reports mean, 95th percentile and maximum wait (the last one is the starvation number), energy as floors travelled, stops, and how many passengers were still waiting when time ran out. Pick a second policy and both replay in sync on the same traffic with the better number highlighted. Then flip to the disk view and the identical run is redrawn as cylinder across, time down, one zigzag per car: the diagram from the textbook, with the lesson that SCAN on a building is SCAN on a disk made literal. Six presets come as readable starting code, and on the textbook trace they move exactly 640, 236, 236 and 208 cylinders. Instructors write scenarios as small JSON files with seeded traffic generators (morning rush, lunch spike, a trap where one person on floor 1 waits while a stream rides between 30 and 40 and SSTF never comes down), can mark a scenario hidden for grading, and share everything by link.

The idea called for Supabase to hold scenarios and a class leaderboard. There is no server: the leaderboard lives in the browser, stores only names, scores and an eight-character hash of the policy, and travels as CSV or JSON that students hand in or merge. The honest limitation is that "hidden" is hidden in the interface only; the scenario is compressed inside the share link, so a student who decodes the URL can read the traffic. The model is also deliberately simple: a car goes straight to the floor the policy named and does not stop for anyone on the way, which is exactly what a disk head does and what makes the two views the same algorithm, but it is less like a real elevator than a controller that picks up hall calls en route.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/elevator-algorithm-lab/README.md) for more details on the code or try it at <https://elevator-algorithm-lab.hintwise.org>

(Last update October 2026)

### [Where Does It Say](https://where-does-it-say.hintwise.org)

Students ask the same logistics questions all term ("can I use AI on lab 3?", "is the late penalty per day?"), and a general chatbot answers them confidently even when the syllabus says nothing. Where Does It Say turns that around: it may only answer by pointing at a sentence. The instructor drops in the syllabus, assignment specs and course policies (PDF, Markdown or plain text), and every answer is a passage copied from them, checked word for word against the document and highlighted in place in a side-by-side viewer, with the section and page it came from. If nothing qualifies, it says "Not stated in the course documents," names the words in the question the documents never use, and logs the question. A student can also mark a real quote as not answering the question. Students export their logs, and the instructor loads them into a gap report: unanswered questions grouped by week and by similar wording, plus the words students keep using that the syllabus never contains. A second tab checks quotes pasted from anywhere, such as a chatbot's answer; a changed quote ("10% per week" for "10% per day") is shown next to the closest real passage with the altered words marked. The whole course pack travels compressed inside the share link, so there is no server and nothing is uploaded.

The idea called for Claude Haiku behind a serverless function to propose quotes, with code verifying them. I kept the verifier and replaced the model with keyword retrieval (BM25 over sentences, a small synonym table for course logistics, and matching that knows "lab 3" falls inside "labs 1 to 4" but not "labs 5 to 8"). It is free, instant and gives the same answer every time. The limitation is that a verified quote is real but not necessarily relevant, and a question worded very differently from the syllabus can be refused even when the answer is there. Both cases end up in the gap report, which is the point. PDF support extracts the text layer, so scanned syllabi need OCR first.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/where-does-it-say/README.md) for more details on the code or try it at <https://where-does-it-say.hintwise.org>

(Last update September 2026)

### [Cipher Ladder](https://cipher-ladder.hintwise.org)

A frontier model cracking a 370-year-old cipher made the news this month, which is a good excuse to teach the old craft. Cipher Ladder is a six-rung course in classical cryptanalysis: Caesar, affine, Vigenere, columnar transposition, monoalphabetic substitution, and homophonic substitution, each unlocked only after the previous one is solved. Beside the ciphertext sits the workbench a student actually needs: letter, bigram and trigram frequencies drawn against the English baseline, index of coincidence for every candidate key length with the English and random lines marked, a Kasiski table of repeated trigrams and the periods that divide their distances, a per-column chart for Vigenere, and keyboard-only substitution and symbol boards that update the decryption as you type. Hints come from a budget the instructor sets and each one reveals a single piece of the key. After a solve, a deterministic solver attacks the same ciphertext and its step log appears next to your own path: which shift chi-squared preferred and whether the "tallest bar is E" guess held, where Kasiski and IC disagreed, every read order tried for the columns, how the trigram hill-climb converged, and, for the homophonic rung, exactly which letters it still had wrong. Instructors build their own ladder (cipher, key, text, hint budget per rung) and the whole assignment is encoded in the link; students download a progress file and a dashboard reads any number of them.

The idea called for an LLM debrief and a Supabase roster. I replaced the LLM with a written-out program because a program can show its evidence, is free, and fails honestly: on the homophonic rung it usually leaves a couple of rare letters swapped and says so. The limitation is the language model behind the solvers, which is trained on only about eleven thousand letters of the bundled public-domain passages. It is calibrated for texts of a few hundred letters; give the substitution or homophonic solver a short instructor text and it will overfit garbage into fluent-looking English, which the confidence score now discounts but does not cure. There is no server, so the dashboard only knows about the files a student hands in.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/cipher-ladder/README.md) for more details on the code or try it at <https://cipher-ladder.hintwise.org>

(Last update September 2026)

### [Repo Weight Map](https://repo-weight-map.hintwise.org)

Every term a student repo arrives with a virtualenv, a node_modules, a 400 MB dataset, or a build folder committed, and nobody notices until a push fails or a clone takes ten minutes. Repo Weight Map is the diagnostic: pick a folder in the browser and it draws a zoomable treemap of where the bytes are, colored by what they are (source, dependencies, generated output, data, media, the .git directory itself), then runs nineteen rules that know what junk looks like in Python, Node, JVM, .NET, Unity, C++, Rust, and Terraform projects, including a committed venv spotted by its pyvenv.cfg, bin/ and obj/ only when a .csproj sits next to them, and Unity's Library/ only under a folder that also has Assets/ and ProjectSettings/. Each finding explains why the files do not belong in git, shows the bytes at stake, and contributes its .gitignore lines. Untick the ones that are wrong for your project and the before/after estimate and the diff against your existing .gitignore update. A standalone HTML report can be downloaded and attached to a help request. Files never leave the tab: only names and sizes are read, plus the root .gitignore so it does not suggest lines you already have.

The treemap is a hand-written squarified layout rather than d3, and there is no backend, no API, and no runtime dependency. The limitation is the half of the idea I skipped: history mode, which would read the .git packfiles to find large blobs that were deleted from the tree but still live in every clone, and print the filter-repo command to purge them. That needs a delta-resolving pack reader in the browser and it did not fit the weekend. The app does count .git and will tell you, usually correctly, that it is bigger than the cleaned tree, but it cannot tell you what is inside.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/repo-weight-map/README.md) for more details on the code or try it at <https://repo-weight-map.hintwise.org>

(Last update September 2026)

### [CSS Scheduler](https://uwb-css-scheduler.netlify.app)

Every year our teaching coordinator places about 80 sections across roughly 50 instructors, and the working document is a spreadsheet. The constraints that actually bite are mundane: nobody can teach two courses in the same slot, someone is on sabbatical in Winter, a teaching professor owes a set number of courses. CSS Scheduler does not try to make the decision. It makes the constraints visible while a human makes it. Instructors sign in with their UW Google account and submit their own preferences (which quarters, how many sections, each course rated eager, willing, reluctant or unqualified, preferred days, times and modality, and how many new preps they will take on). A pure conflict engine then checks a draft schedule against twelve rules, from hard errors like a double-booked instructor or room down to info notes like an unwanted modality. It does no I/O, so it can rerun on every drag.

The seed data came from parsing three real quarterly time schedules (Autumn 2025 through Spring 2026): 240 sections, 199 of them staffed. That turned up two things guesswork would have got wrong. CSS runs on a fixed grid of six two-hour blocks against MW and TTh, with single days for hybrid sections, and 21 people taught CSS courses without appearing on the faculty page, so the instructor table is editable rather than scraped from the directory. Teaching load is a rank baseline (8 for teaching track, 5 for tenure track) minus release rows, each with a reason and optionally pinned to a year, so a chair's standing release and a one-year grant buyout both still make sense a year later. There is no backend server: React on Netlify, Supabase for Postgres, Google OAuth and row level security (19 tables, 37 policies). An RLS regression test and a 20-check end-to-end test sign in a throwaway account through the real auth API and try to escalate its own role. Sign-ins are logged by a trigger on the auth table rather than by the app, so a client bug cannot skip them.

The honest status: two of five planned iterations are done. Preference collection works; the drag-and-drop assignment board the conflict engine was written for comes next, then reporting. There is no solver, by choice, though the data model leaves room for one, and reminder emails are not built. Login is restricted to uw.edu accounts, so it is not open to the public. The repo also keeps a verbatim log of the first build session: every prompt, every question asked back, and the options I turned down, which is often the more useful half of a decision record.

See [README](https://github.com/pisanuw/css-scheduler/blob/main/README.md) for more details on the code or try it at <https://uwb-css-scheduler.netlify.app> (UW login required).

(Last update September 2026)

### [Agent Blast Radius](https://agent-blast-radius.hintwise.org)

Every MCP server, browser AI sidebar, and coding-agent allow rule was a reasonable yes on the day you clicked it. Added up, most of us have no idea what our AI tools can now reach. Agent Blast Radius reads the configs you already have (Claude Desktop, Cursor, VS Code and Claude Code MCP files, Claude Code permission settings, Chrome extension manifests, VS Code extension `package.json`s) and scores every tool from 0 to 100 across five dimensions: filesystem, shell, network, credentials, and browser data. A filesystem server pointed at your home directory is not the same as one pointed at a project folder. A Docker server with the Docker socket mounted is root on your machine. A `Bash(curl:*)` allow rule is broader than it looks. Each capability comes with one plain sentence on what could go wrong and the exact bit of config that triggered it. Along the way it catches plaintext API keys, database passwords sitting in command-line arguments, unpinned `npx` packages that fetch whatever was published last night, and tools set to auto-approve. You drop the files into the page, nothing gets uploaded, and you can download the report as a single HTML file.

The idea asked for a local CLI that finds the files by itself. I built a static web page instead, so there is nothing to install, but the price is that you have to go find the files yourself (the page lists where each tool keeps them). The honest limitation is that it only scores what a config declares. It never reads a server's code, so it recognizes known servers by name and treats anything it does not recognize as a program running with your full privileges. That is the right default, but a scary fork with a friendly name will look friendly.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/agent-blast-radius/README.md) for more details on the code or try it at <https://agent-blast-radius.hintwise.org>

(Last update September 2026)

### [Digital Student Assistant](https://digital-student-assistant.com/)

A tutor that hands a data structures student working code is worse than no tutor at all. Digital Student Assistant is the teaching assistant for my CSS 342/343 courses, and the interesting part is what it refuses to do. Answer-withholding is enforced as a per-turn, machine-checkable contract rather than a line in a system prompt: a non-LLM policy core reads trusted learner state and sets a ceiling on an eight-rung help ladder, a deterministic detector strips solution code out of replies, and a separate judge checks each risky reply against the contract before it is sent. The design, and the method used to tune it against scripted student personas, are written up in [Teaching an LLM Tutor to Withhold the Answer](https://arxiv.org/abs/2608.12292).

What it does say comes from my own course rather than the internet. An offline pipeline ingests the real materials (existing PowerPoint lectures, Whisper transcripts of my own recordings, the textbook, assignment specs, Canvas PDFs, the course GitHub repos, even the course Discord) into roughly 12,000 indexed documents across nine collections, extracts a voice profile from them, and generated all 40 lecture decks plus a 40-chapter textbook the app serves next to the chat. Progress is gated by mastery: 136 learning goals, each with a pool of eight questions, where failing to show a prerequisite blocks a code attempt but never a conceptual question, and a deferred exam snoozes for a day instead of following the student around. Every reply carries a thumbs up and down, a thumbs down asks what was wrong, and anything flagged reaches me by email the next morning with a deep link straight to that message in the transcript.

Two honest notes. This is the one project I run on a real Anthropic API key rather than the claude CLI, so every student turn costs money and clearing that key is the kill switch. The infrastructure is otherwise deliberately cheap: Render plus a free-tier Supabase Postgres that pauses itself after a week of no traffic, which took the login page down once before a keep-alive job and a database health indicator went in. The pilot numbers are modest and stated as such, 100 of 100 prompts answered without errors and 31 of them citing a specific slide, with correctness spot-checked on a sample rather than verified across the whole run. Login is whitelisted, so this is available to UW students at this point and not to the public.

Source is not public for this one. Try it at <https://digital-student-assistant.com/>: sign in with the demo account `demo@hintwise.org` (no code needed) to look around (student accounts are limited to UW addresses for now).

(Last update September 2026)

### [MyChessMaster](https://mychessmaster.net/)

Stockfish already knows which of your moves were bad. What it cannot tell you is why you played them, and that is the part a club player actually needs. MyChessMaster splits the job. The engine evaluates every position (MultiPV 3) and flags the moves that lost real win probability; the coach model is handed only those moments, with the FEN, the move played, the engine's top lines, the phase and the clock, and is told to reason from those lines and invent nothing. It returns a reusable pattern name, an error category, one paragraph of explanation, and the question you should have asked before moving. Even time pressure is stamped from the `%clk` comments rather than asked of the model. That division is the whole design: the engine owns the truth, the model owns the language.

Everything then accumulates. Mistakes become spaced-repetition drills built from your own games, and the protocol matches the error: conversion and endgame failures are played out against a strength-limited engine until you hold the win, calculation errors demand the line several moves deep, opening deviations become flashcards, and quiet decoy positions from your own games are mixed in so detection gets trained and not just solving. Correct means within 3 win-probability points of best, strict in a balanced position and forgiving in a decided one. Import an opponent's games (FIDE export, lichess or chess.com username) and you get a dossier cut to the colour they will have against you, a prep sheet where every claim cites its evidence, punish drills from their mistakes, and a Prepare page that plans the deck by days to go: the whole deck far out, the misses and top lines at four days, the sheet quiz on the day. Afterwards a debrief reports which prepared positions came up and which critical moments fell outside every line you had prepared.

It all runs on your machine. Games stay in a local `data/` folder and the only thing that leaves is the text of a critical moment, sent to the claude CLI on a normal subscription, so there is no API key and no per-game cost. The limits follow from that: analysis depth is your hardware's problem, the public site is a read-only mirror published from the machine doing the analysing, and this is a club of three plus an admin, not a product. Scouting needs an opponent with public games; with none it falls back to a prep built from your own games against players in that rating band. And the whole thing is tuned for one player at FIDE ~2000, so the thresholds, drill protocols and tone of the explanations all assume someone who knows why a move is bad once you point at it.

Source is not public for this one. Try it at <https://mychessmaster.net/>

(Last update September 2026)

### [Prompt Shrink Ray](https://prompt-shrink-ray.hintwise.org)

Every production prompt accumulates cruft: "please," "in order to," the same instruction restated in three sections because nobody remembers writing it the first time. Prompt Shrink Ray takes the whole thing apart into labeled sections (system, context, examples, task) by explicit label or by shape (a `You are...` opener, matched `Input:`/`Output:` pairs), then compresses each one at a level you pick: strip filler words, simplify verbose phrasing (`in order to` becomes `to`), drop a sentence that already appeared earlier in the prompt, or trim a long run of few-shot examples down to two with a note of how many got cut. Fenced code is hidden behind a placeholder before any of that runs, so a rule never touches the code you actually pasted. What comes back is a live token-and-cost estimate, a word-level diff of exactly what moved, and a retention score that names every number, quoted string, or proper noun the compression dropped, so "it looks shorter" comes with a receipt.

The idea wanted two Claude calls: one to compress, one to judge whether the compressed version still meant the same thing. Both are rule tables instead, so the same prompt always compresses the same way, offline and free, and "did it still mean the same thing" becomes a narrower but checkable question: did it keep every number and code fragment, not a fuzzy judgment call from a second model. Token counts use the characters-over-4 rule of thumb providers themselves quote for English text, not a real tokenizer, so they are for comparing before and after, not for an actual invoice.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/prompt-shrink-ray/README.md) for more details on the code or try it at <https://prompt-shrink-ray.hintwise.org>

(Last update September 2026)

### [Summit Navigator](https://summit-navigator.hintwise.org)

Conference programs are laid out for desktop monitors and read in hotel hallways on phones. Summit Navigator takes the inaugural ACM AI Leadership Summit (Hyatt Regency Atlanta, Aug 30 to Sep 2, 2026) and turns the program into something you can drive with a thumb: day tabs pinned to the top, sessions grouped by start time, eleven color-coded track chips, search that matches titles, speakers, rooms, and descriptions, and a star on every session that builds a "my agenda" view saved in the browser. A now/next banner works off the conference clock in Atlanta no matter where you are, and one toggle flips every listed time into your own timezone with exact IANA math. The whole conference lives in one JSON file the app validates loudly on startup, so pointing it at a different conference is a data edit, not a rewrite.

The honest limitation is the data itself: the build machine could not reach aisummit.acm.org (network egress policy), so the bundled schedule is reconstructed from ACM's public announcements. Real venue, real dates, real tracks and keynote speakers (LeCun, Barto, Brooks), illustrative session times and rooms, and the footer admits as much. Also, the summit ended the day before this was built. Oh well: the app is the reusable part.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/summit-navigator/README.md) for more details on the code or try it at <https://summit-navigator.hintwise.org>

(Last update September 2026)

### [Cron Cartographer](https://cron-cartographer.hintwise.org)

`15 4 * * 1-5` tells you nothing at a glance. Paste it here and it comes back as "At 04:15 on Monday through Friday" plus a calendar heatmap of the next 30, 90, or 365 days with every firing marked; hover a day for the exact times. It reads five-field cron (names, steps, wrap-around ranges like `FRI-MON`, the `@daily` shortcuts), a working subset of RRULE, a pasted GitHub Actions `schedule:` snippet, or plain English: type "every weekday at 4:15am" and get the cron expression back, with a note for every assumption it made. Two timezone pickers, one for where the job runs and one for where you are, and the daylight-saving edges are handled the way cron actually behaves: the 2:30am job in Los Angeles simply does not fire on March 8, and the page tells you so, while the ambiguous 1:30am in November fires once, not twice. Even the odd corner where `0 0 13 * 5` means the 13th OR any Friday is honored. A share link carries the whole thing in the URL.

The idea wanted the Claude API for the English-to-cron part and npm packages for the parsing. Hand-written rules do both: same phrase, same cron, offline, free, zero runtime dependencies, and the timezone math builds exact offset tables from the browser's own IANA data instead of trusting a library. The limitation is the usual one for rules: the English parser knows a fixed set of phrasings, and anything past them gets "could not understand" rather than a guess. Ask for "every 2 weeks" and it tells you plain cron cannot say that, which no cron string ever warned anyone about.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/cron-cartographer/README.md) for more details on the code or try it at <https://cron-cartographer.hintwise.org>

(Last update September 2026)

### [Type Witness](https://type-witness.hintwise.org)

Paste a TypeScript snippet and the compiler's reasoning plays back as a story, one narrated step per expression. `const x = 42` keeps the literal type 42 while `let y = 42` widens to number, and the step says why. A call to a generic function shows the declared signature, the binding the compiler picked (T = string), and the resolved signature side by side. The unannotated `word` in `["a"].map(word => word.length)` explains that its type flowed in from the array, and inside `if (typeof v === "string")` the same v that was declared `string | number` shows up narrowed, with the declared and narrowed types both on the card. Compiler errors are threaded into the story right after the step where inference went astray, so you can rewind to the exact moment the code and the compiler stopped agreeing. Hover any expression for its type, click it to jump to its step, or hit play and watch the whole thing unfold. Students see the type system think; I have watched plenty of them treat it as a wall that says no.

For once the idea had nothing for me to replace: no LLM, no backend, just the real TypeScript compiler (pinned at 5.6.3) running in a Web Worker with all 57 ES2022 lib files bundled in, so analysis is exact, offline, and nothing you paste leaves the browser. Every sentence of narration is filled in from what the checker actually computed, so the explanation cannot drift from the code. Two honest caveats: recovering the T = string bindings reads internal compiler state that the public API does not expose (it degrades gracefully if that ever changes shape), and shipping a compiler to the browser costs about 1 MB gzipped on first load.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/type-witness/README.md) for more details on the code or try it at <https://type-witness.hintwise.org>

(Last update August 2026)

### [Prompt Genome](https://prompt-genome.hintwise.org)

Paste a prompt and it comes back as a strand of typed genes: role, persona, context, task, constraint, format, example, each color-coded and each showing why it got its label ("forbids something", "imperative verb"). A lint pass scores the genome 0 to 100 and points at the weak spots: no task, "various things, etc.", asking for brief and comprehensive in the same breath, constraints that only say what to avoid. Every gene offers three canned rewrites (Harden it, Soften it, Make it checkable), previewed with the changed words highlighted, and a side-by-side diff shows the prompt as pasted against the prompt as edited. Good genes go into a library with tags and search, and a share link carries the whole genome inside the URL hash, so there is no server to keep alive.

The idea wanted Claude to do the parsing and write the alternatives. I used rules instead: cue patterns for segmentation, hand-written templates for the mutations, an LCS diff for the comparison. Same paste, same genome, offline, free. The limitation follows directly: the classifier only knows the cues it ships with, so an unusual sentence lands in "context" with an honest "no strong signal" note, and the mutations are mechanical rephrasings, not fresh ideas. The idea also wanted to diff model responses, and without API calls there are no responses to diff; the prompt diff and the lint score stand in for that.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/prompt-genome/README.md) for more details on the code or try it at <https://prompt-genome.hintwise.org>

(Last update August 2026)

### [Code Analogy Forge](https://code-analogy-forge.hintwise.org)

Paste a code snippet or just type "recursion", pick your audience (curious child, high school student, CS undergrad, non-technical adult), and get three analogies from three different everyday domains, each with a small table mapping code terms to the analogy. Switching the audience swaps the entire text, not just the vocabulary: the child hears about a present that is a box inside a box inside a box, the undergrad gets the same imagery tied to base cases, unwinding, and stack frames. A detector works out what your paste shows from keyword mentions and code shapes (lo/hi/mid bounds for binary search, .push() plus .pop() for a stack), and for recursion it extracts the actual function body, by brace matching or Python indentation, to check the function really calls itself. Save the good ones to a library with tags and search, copy any card as Markdown for slides, or send a read-only share link that needs no server: the link encodes ids into the URL hash and resolves against the corpus shipped with the app.

The idea called for Claude to write the analogies and Supabase to store them. I wrote the analogies up front instead: 47 concepts times 3 domains times 4 audiences is 564 short texts, every mapping checked by a person, same input same output, offline, free. localStorage replaces Supabase. The limitation is the flip side of the corpus: the forge knows exactly 47 concepts (variables through heaps, HTTP, garbage collection, and operating systems), and anything outside them gets an honest "no known concept detected" rather than a fresh analogy. The original pitch wanted the open-ended tail, and that part really did need the LLM.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/code-analogy-forge/README.md) for more details on the code or try it at <https://code-analogy-forge.hintwise.org>

(Last update August 2026)

### [HAR Detective](https://har-detective.hintwise.org)

Export a HAR file from the DevTools Network panel (right-click, "Save all as HAR"), drop it on the page, and get the analysis you normally do by squinting at a wall of requests: an interactive waterfall plus a ranked list of what is actually wrong. Ten detectors cover the classics: N+1 loops (/api/products/1 through /8 becomes one finding with the batch-endpoint fix attached), static assets served without cache headers, hundreds of KB of JSON that never met gzip, redirect chains, API calls running single-file when they could run together, duplicate fetches, failing requests, slow server think-time, oversized payloads, and HTTP/1.1 origins paying DNS and TLS over and over. Each finding shows the guilty requests, the wasted bytes or milliseconds, and a copy-paste fix; click one and the rows light up in the waterfall. The whole report exports as Markdown for a PR.

The idea called for Claude to read the request data and write the report. HTTP performance problems are a small, well-known catalogue, so hand-written rules do the job: same HAR, same report, offline, and the file never leaves the browser (HAR exports are stuffed with cookies and session tokens, so this matters more than usual). The limitation is that rules judge shape, not intent: a detector can see that three API calls ran strictly one after another, but not that your app needed the first response to build the second request, so some findings are the app working as designed. It flags; you decide.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/har-detective/README.md) for more details on the code or try it at <https://har-detective.hintwise.org>

(Last update August 2026)

### [Claude for STEM Professors](https://github.com/pisanuw/claude-for-stem-professors)

A guide for faculty who have seen the demos and want to ship something: from zero to a deployed course app, no programming background required. The bet behind it is that the hard part for professors is not prompting, it is plumbing. So the first half is accounts, tokens, and connectors (GitHub, Netlify, Render, Canvas), and only then come three destination projects with paste-ready starter prompts: a course website live on Netlify in under an hour, an auto-graded practice-problem app students use before exams, and a Canvas assistant on Render that drafts announcements from live roster and assignment data.

Two things I insisted on. The guide is dated, not evergreen: everything was verified against vendor documentation in August 2026, the version sits at the top, and when a button wanders, the linked docs win. And token hygiene is a full section rather than a footnote, written from experience: tokens are passwords, a Canvas token carries FERPA-protected student data, and every paste-a-token session ends with rotate or delete. Every starter prompt closes with "Ask me any questions before you start", the guide's single highest-value habit, because Claude's guesses are plausible and wrong in exactly the ways that waste your afternoon. Ships as one README plus a printable PDF (pandoc and weasyprint) with the URLs spelled out for reading away from a screen.

See [README](https://github.com/pisanuw/claude-for-stem-professors/blob/main/README.md) to get started; the printable PDF is in the repo.

(Last update August 2026)

### [SQL Replay](https://sql-replay.hintwise.org)

Type a SELECT, paste some CSV (or use the bundled customers/orders tables), and watch the query execute one stage at a time: FROM, JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT. Every stage shows the actual rows: joined rows merge with their partners, LEFT JOIN survivors get NULL padding, rows that fail WHERE are struck through with the evaluated condition sitting next to them, groups collapse with their member lists. A narrator explains each stage from the real execution counts ("3 rows pass, while 2 rows fail and are removed"). Students pick up SQL syntax in a week and then spend a quarter with no mental model of what the database does with it. Watching the rows move is the model. The whole workspace, query plus data, is encoded into the URL hash, so a puzzle query goes to a class as a plain link.

The idea suggested an optional Claude API narrator. I made it the mandatory non-Claude narrator instead: every sentence is a template filled with numbers the executor just computed, so the explanation cannot drift from the screen, and the semantics underneath are the real thing (three-valued logic, Kleene AND/OR, COUNT(x) skipping NULLs, inclusive BETWEEN). The limitation is the point: it replays the logical clause order on tables capped at 200 rows, with no planner, no indexes, and no subqueries. A real engine would almost never execute a query this literally, so this teaches what a query means, not how a database makes it fast.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/sql-replay/README.md) for more details on the code or try it at <https://sql-replay.hintwise.org>

(Last update August 2026)

### [Sound Sketchpad](https://sound-sketchpad.hintwise.org)

Type "muffled explosion heard from underground" and it plays one. The description runs through a word-to-DSP recipe book: 20 base sounds (explosion, coin, laser, rain, bell, heartbeat) and 18 modifiers (muffled, tiny, metallic, underwater, retro), each modifier rewriting the recipe by re-filtering, re-pitching, or bolting on ringing partials. The app shows exactly which words matched, draws the waveform, lists every layer's signal chain (oscillator to filter to envelope to gain), and gives you sliders for pitch, length, brightness, echo, and volume. One button exports a WAV at 16 or 24 bit. Same words, same sound, every time; a Variation button re-rolls only the noise seed.

The idea called for Claude to turn the description into Web Audio code. I replaced it with the recipe book, and skipped Web Audio for synthesis too: a pure sample-by-sample DSP engine (swept oscillators, seeded noise, ADSR envelopes, biquad filters, echo, bit crush) renders the exact buffer the browser plays, which means the tests assert on the actual samples you hear and the WAV export is a byte-for-byte re-render. The limitation is the vocabulary: 20 bases and 18 modifiers cover the game-jam staples, but describe anything outside them and you get a generic whoosh and a hint about words that work. The open-ended tail really did need the LLM.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/sound-sketchpad/README.md) for more details on the code or try it at <https://sound-sketchpad.hintwise.org>

(Last update August 2026)

### [Code Review Gauntlet](https://code-review-gauntlet.hintwise.org)

A code snippet appears with one to three planted defects and a countdown. Click the lines you would flag in review, submit, and everything is revealed: the off-by-one you caught, the SQL injection you sailed past, each with its root cause and fix. Scoring punishes spraying: 100 points per defect found, minus 25 for every clean line flagged, and the time bonus only pays out when you found them all. A radar chart tracks accuracy across logic, null-safety, security, performance, and style, so after a dozen rounds you can see which category you keep missing. There is also a daily challenge: the date is hashed into the puzzle seed, so everyone gets the same round with no server behind it.

The idea called for Claude to generate endless fresh puzzles and Supabase for a leaderboard. I skipped both. Puzzles come from a seeded mutation engine: 11 hand-written clean snippets (JavaScript, Python, SQL) and a catalogue of 51 single-line defects, from inverted guards to timing-unsafe hash comparisons, each rewriting exactly one line so the generated code always parses. Same seed, same puzzle, offline, free. The honest limitation is the flip side: 51 defects is not an infinite supply, and a regular player will start recognizing templates within a week or two. The original pitch really did need an LLM for that part.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/code-review-gauntlet/README.md) for more details on the code or play it at <https://code-review-gauntlet.hintwise.org>

(Last update August 2026)

### [UI Diff Lens](https://ui-diff-lens.hintwise.org)

Drop in before and after screenshots of a UI and every changed region gets boxed and named: layout shift, spacing nudge, color restyle, text edit, visibility fade, added, or removed. Each box carries a confidence and the actual evidence ("the same content reappears 8px right, match 100%"). Pixel-diff tools already tell you where pixels differ; the useful part is naming the kind of change, so a reviewer can wave through nine color tweaks and stare hard at the one layout shift. Filter the overlay by type, then export an annotated PNG or a standalone HTML report for the PR.

The idea called for Claude Vision to do the classifying. It turned out to be classical image processing all the way down: a perceptual pixel diff with anti-aliasing detection finds the changes, clustering groups them into regions, and each region runs a gauntlet of checks (is one side just background, does the content reappear at an offset within 48px, is one side an alpha-blend of the other, do the edges correlate while the palette moved). Deterministic, offline, and screenshots never leave the browser. Heuristics have edges, though: a wide element nudged a few pixels produces two thin changed strips, and if they land far enough apart the tool reports an add plus a remove instead of one spacing change.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/ui-diff-lens/README.md) for more details on the code or try it at <https://ui-diff-lens.hintwise.org>

(Last update August 2026)

### [Shortcut Sprint](https://shortcut-sprint.hintwise.org)

A flashcard app for your fingers. It shows a task ("Go to definition", "delete the current line"), you press the shortcut, and SM-2 spaced repetition (the SuperMemo algorithm from 1990, same family as Anki) decides when you see that card again: instant recall pushes it out days, then weeks; fumbling brings it back tomorrow. VS Code, Chrome DevTools, Figma, and Vim come bundled, including multi-chord sequences like Ctrl+K Ctrl+S and Vim's ciw, and instructors can upload a JSON set for whatever tool their course uses. A per-tool mastery radar and a daily streak provide just enough guilt to keep the habit going.

The idea called for Supabase to hold progress. I skipped it: localStorage does the job, so there are no accounts and nothing leaves the browser. The matching layer turned out to be the interesting part, because a keypress has two readings (the physical key and the character it produced) and Vim's $ needs one while Ctrl+Shift+[ needs the other, so every press is matched both ways. The limitation is baked into the platform: a web page cannot capture browser-reserved shortcuts, Ctrl+W closes the tab no matter how much preventDefault you throw at it, so the one shortcut everyone knows is the one this app cannot teach.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/shortcut-sprint/README.md) for more details on the code or try it at <https://shortcut-sprint.hintwise.org>

(Last update August 2026)

### [Migration Diff Narrator](https://migration-diff-narrator.hintwise.org)

Paste two versions of a database schema, or two versions of your TypeScript interfaces, and get every change named and judged: safe, caution, or breaking, each with a one-sentence migration note ("Existing NULLs make this fail; backfill the column before adding the constraint"). Renames are inferred instead of being reported as a drop plus an add, so `user_name` becoming `username` shows up as a rename warning rather than a data-losing delete. One button copies the whole thing as a Markdown checklist ready for a PR description. Schema changes are the most dangerous part of a deploy, and the diff between two migration files is usually raw SQL a reviewer has to simulate in their head. This turns that into a ten-second scan.

The project idea called for the Claude API to classify each change. I skipped it. The taxonomy of schema changes is small and enumerable, so a fixed rule set does the job: same diff, same verdict, every time, offline, nothing you paste leaves the page. The honest limitation is parser coverage: it reads the common subset of SQL DDL (CREATE TABLE, ALTER, indexes, enums) and object-shape TypeScript interfaces, not every dialect corner, and it warns you when it skips something it does not understand.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/migration-diff-narrator/README.md) for more details on the code or try it at <https://migration-diff-narrator.hintwise.org>

(Last update August 2026)

### [Schema Storyteller](https://schema-storyteller.hintwise.org)

Point it at a schema (SQL DDL, Prisma, or JSON Schema) and it tells you the story: which entities exist, how they relate, which tables are just join tables, and what `usr_actv_flg` was probably meant to say. A rule-based reviewer then lists what is likely missing: primary keys, indexes on foreign keys, uniqueness constraints. Export the whole narrative as Markdown and paste it into the design doc that should have existed in the first place.

No LLM here either, on purpose. A hand-written parser and a fixed rule set replace the suggested Claude API calls, so the narrative is free, offline, and reproducible, which also means it is templated: the prose will not win any literary awards, and the reviewer only knows the rules I taught it.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/schema-storyteller/README.md) for more details on the code or try it at <https://schema-storyteller.hintwise.org>

(Last update August 2026)

### [Pathfinding Playground](https://pathfinding-playground.hintwise.org)

Draw a grid map, drop in walls and mud (mud costs 5 to enter), then watch A*, Dijkstra, BFS, DFS, and greedy best-first think one expansion at a time, each step narrated from the live algorithm state: which cell got picked, why, and what the g, h, and f values were. The project idea suggested Claude API calls for the narration. I skipped that. Every line is a template filled with the numbers the algorithm just computed, so narration is free, instant, works offline, and always matches what the search actually did, which an LLM cannot promise.

Each algorithm is a generator emitting a uniform event trace, and the canvas renderer and the narrator both consume the same events, so what you see and what you read cannot drift apart. Neighbor order and tie-breaking are fixed, so the same map always produces the identical trace; there is a test for that. The classroom payoff is compare mode plus share links: sprinkle mud, run BFS against Dijkstra side by side, watch BFS march straight through the expensive terrain while Dijkstra detours around it, then hand the exact puzzle to a class as a plain link, because the whole map, start, goal, and algorithm picks are run-length encoded into the URL hash. React + Vite, no backend, 20 vitest cases covering optimality, path validity, maze solvability, and trace determinism.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/pathfinding-playground/README.md) for more details on the code or play it at <https://pathfinding-playground.hintwise.org>

(Last update August 2026)

### [Game Palette Inspector](https://game-palette-inspector.hintwise.org)

Check a game palette against WCAG contrast and eight kinds of color vision deficiency, then get replacement colors that keep the art style. Roughly 8% of male players see color differently, and most game color tooling ignores them. Build a palette by hand, load a preset, or drop a screenshot and have its eight dominant colors pulled out; the vision lab then shows the palette, and the full frame, through protanopia, deuteranopia, tritanopia, their milder forms, and full and partial achromatopsia.

Two parts I like. The confusion report measures color pairs perceptually in OKLab and flags the ones that are clearly distinct with typical vision but collapse under a specific deficiency, naming the worst-case vision type. And the fix studio repairs a failing color by binary-searching OKLCH lightness with hue pinned, so the contrast target is met without repainting the art direction. It is also honest about impossibility: 7:1 against a mid-tone background is sometimes unreachable, and the tool says so instead of inventing a color. The simulation is Machado, Oliveira and Fernandes (2009), applied in linear sRGB and verified against the colour-science reference data. Everything runs in the browser: no accounts, no uploads, no tracking, no runtime dependencies beyond React, all the color math hand-rolled and unit tested. The interface follows its own advice, too: the accent is a protan/deutan-safe cyan and no pass/fail state is carried by color alone. Simulations are good approximations, not ground truth; individual perception varies.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/game-palette-inspector/README.md) for more details on the code or use it at <https://game-palette-inspector.hintwise.org>

(Last update August 2026)

### [Google Flights MCP Server](https://github.com/pisanuw/claude-google-flights-mcp)

An MCP server that hands Claude nine tools for searching flights and watching fares. Google has no official flights API, so this calls SerpAPI's `google_flights` engine, which runs the search server-side and returns structured JSON. You can search one-way, round-trip, or multi-city, filter on cabin class, passengers, stops, and price, follow a `departure_token` to advance leg by leg through an itinerary, and follow a `booking_token` to see which providers sell the fare and at what price. "Nonstop round-trip SEA to NRT, Oct 3 back Oct 17, under $1200" is the whole interface.

The part I actually use is the price watching. Save a search as a watch with an optional target, and `check_prices` re-runs every watch, records what it finds, and reports drops and target hits, with a full price history per watch. A standalone checker script can be put on a schedule for hands-off alerts that fire a native macOS notification. Around 900 lines of Python, no build step, registers with Claude Code in a single command.

Honest limitation: this is scraping as a service, so it inherits SerpAPI's rate limits (the free tier is 100 searches a month) and whatever Google changes about its result pages.

See [README](https://github.com/pisanuw/claude-google-flights-mcp/blob/main/README.md) for setup

(Last update August 2026)

### [Teaching an LLM Tutor to Withhold the Answer](https://arxiv.org/abs/2608.12292)

A paper on the engineering problem behind the Socratic guardrail: a capable model asked nicely, or asked angrily, will not reliably refuse to give an answer it could easily produce. A prompt is not enough. So the tutor enforces answer-withholding as a per-turn, machine-checkable contract instead. A non-LLM policy core reads only trusted learner state and sets a ceiling on an eight-rung help ladder, a deterministic detector strips solution code, and a separate LLM judge checks each risky reply against the contract before it is sent.

The tuning method may be the more portable contribution. Scripted student personas are driven through the live pipeline and re-scored by a stronger model, with every rejection's stated reason recorded, so failures get fixed by cause rather than by vibes and no human subjects are needed to iterate. That surfaced an "over-help ladder" that I did not expect to be so orderly: fix the blatant solution leaks and the tutor starts naming the exact bug; fix that and it starts over-citing general facts. Each fix exposes the next rung. The measure, diagnose, and fix loop generalizes to any agent that has to refuse a capability it has.

Claude was a heavy collaborator on this one, which is a slightly recursive situation: a language model helping write up how to stop a language model from being too helpful.

The tutor it describes is [Digital Student Assistant](https://digital-student-assistant.com/), deployed for CSS 342/343 and listed above.

Read it at <https://arxiv.org/abs/2608.12292>

(Last update August 2026)

### [Teaching Intro AI When the Tools Can Do the Homework](https://arxiv.org/abs/2608.05175)

An experience report on redesigning CSS 382, our intro AI course, once it became clear that a language model could complete most of the assignments in it. The response was not to freeze the curriculum. The classical core stayed (search, adversarial search, MDPs, reinforcement learning) and a strand was added in which students build a language model from scratch, so that a tool they are required to use is also one they are required to understand. Assessment moved to work that resists unattributed automation: in-class exercises, reflective writing, and a defended team project. Examinations were removed entirely. The AI policy went from unmentioned in 2023 to required in 2026.

The center of the paper is the part I did not plan for. The cohort deliberated on and ratified a Student Bill of AI Rights governing *my* use of AI, including a provision that I personally complete any AI-generated assignment before issuing it. The prompt that scaffolded their deliberation was itself AI-generated, and the paper treats that provenance as part of the story rather than a footnote. It also reports the tensions, including students objecting to AI-generated course materials, and is explicit about how little a single-cohort design narrative can actually claim.

Read it at <https://arxiv.org/abs/2608.05175>

(Last update August 2026)

### [How of Happiness Quizzes](https://how-of-happiness.netlify.app/)

Ten chapter quizzes, twenty questions each, with Google sign-in and a leaderboard. React and Vite on the front, Supabase (Postgres, Auth, row-level security) on the back, Netlify for hosting.

Two design decisions carry the whole thing. First, your chapter score is the average of every attempt, not your best, which makes retakes free to take but not free to fail: open with 15 out of 20 and you are capped at 18.3 after three attempts and 19.5 after ten, approaching a perfect score without ever arriving. One bad attempt is permanent. Only a perfect first attempt scores perfectly. The global board sums your chapter averages, so breadth pays and every chapter you play can only add to your total. Second, players show as initials with no photo by default, because signing in with Google should not publish your full name and face to a public page. That default is enforced in the database rather than the interface: the leaderboard view returns a photo only when the player opted in, the profiles table is readable only by its owner, and players hold update rights on exactly two columns, so nobody can point their avatar at an arbitrary image.

Questions live in JSON, one file per chapter, with a seed script that validates before it writes.

See [README](https://github.com/pisanuw/quiz/blob/main/README.md) for more details on the code or play it at <https://how-of-happiness.netlify.app/>

(Last update August 2026)

### [Building with AI: a mini workshop](https://mini-ai-app-workshop.netlify.app)

A one-hour hands-on session that takes complete beginners from "AI is a mystery" to a working web app they built by describing it. Not a lecture about AI, and no code shown: the participants each end the hour with something on a screen that they made.

The repo is the whole kit rather than just the slides. A self-contained HTML deck, a participant handout with the prompt recipe, an easy/medium/hard menu of app ideas and ready-to-paste starter prompts, a list of a hundred small app ideas, and a facilitator guide with minute-by-minute timing, the live-demo script, rescue prompts for when someone is stuck, and troubleshooting. The handout is also translated into Turkish. Anyone can pick this up and run the session; that was the point of writing the facilitator guide rather than keeping the timing in my head.

Run it yourself from <https://mini-ai-app-workshop.netlify.app>

(Last update July 2026)

### [LTMS: A Truth Maintenance System in Python](https://github.com/pisanuw/ltms)

A logic-based Truth Maintenance System and pattern-directed reasoning engine in pure Python, following Forbus and de Kleer's *Building Problem Solvers* (MIT Press, 1993). The system maintains belief across a set of propositional clauses using Boolean Constraint Propagation, records well-founded support for every derived value, backtracks in a dependency-directed way when it hits a contradiction, and can explain why it believes anything it believes. Assert `p or q`, then assert `not p`, and it concludes `q`. Assume it is raining and it will conclude the ground is wet; retract the assumption and the wet ground goes back to unknown rather than lingering as an orphaned conclusion. That retraction behavior is the entire point of a TMS, and it is what separates it from a rule engine that only ever adds.

The reason to build it: JTMS and ATMS have a few toy ports, but the clausal-BCP LTMS with dependency-directed backtracking is close to unported outside Lisp and Racket. This is a clean, typed, tested version, roughly 6,300 lines across 16 modules, published on PyPI as `ltms` 0.1.0 under MIT. It goes past the base implementation into indirect proof, closed-world assumptions, dependency-directed search, prime implicates for logical completeness, and a SAT-style two-watched-literals BCP engine, with differential tests against PySAT. World models can live in `.kb` data files instead of Python, and those files carry `expect` lines that self-check when the file runs.

Alongside the code is a [documentation site](https://pisanuw.github.io/ltms/) with a 17-chapter study companion walking through the concepts, the runnable examples, and worked solutions to the book's exercises. The book itself comes from the Qualitative Reasoning Group at Northwestern, which is where my own qualitative-reasoning PhD came from, so this is partly a thirty-year round trip: the algorithms I learned in Lisp, rebuilt in Python with a language model as the pair programmer.

Still missing: a deployed site where you can type in rules and facts and watch belief change, retract an assumption, and ask the system why. That is the next piece.

See [README](https://github.com/pisanuw/ltms/blob/main/README.md) for more details on the code, or read the [study companion](https://pisanuw.github.io/ltms/)

(Last update August 2026)

### [Ladder Games](https://word-path.netlify.app/)

Two puzzle games in one app, sharing a structure and a stubborn design principle. **Word Ladder** asks you to change one letter at a time to climb from a start word to a target, scored on how close your path came to the shortest one. **Number Ladder** gives you a set of numbers and the operators `+ − × ÷ ^` and asks you to hit a target, Countdown-style, using each number at most once. Both offer Free Play and a Climb Mode that keeps raising the difficulty until you decide to stop.

The dictionaries are the interesting part of the word game: 26,419 entries across English words, Turkish words, English names, and Turkish names, at lengths 3 through 7. Each file holds only the largest connected component of the one-letter-change graph for that category and length, so puzzle generation is structurally incapable of handing out an unsolvable pair. The math side has the mirror-image guarantee: a memoized solver searches every reachable set of remaining numbers, both to verify a generated puzzle has a good solution and to show you the best possible result next to your own afterwards. The operator rules are deliberately unambiguous (subtraction is always `|a − b|`, division is always larger over smaller and only when it divides evenly) so a correct idea never fails on move order. UI is bilingual, English and Turkish.

The Hint button is the Socratic guardrail in miniature. Word Ladder tells you which letter position to change, never what to change it to. Number Ladder highlights which two numbers to combine, never the operator or the result. Each hint costs a flat 10 points off the round, so hint use limits itself without needing a cap. React + Vite, no backend required to play; an optional Supabase table adds a public leaderboard that records hints used alongside the score.

See [README](https://github.com/pisanuw/word-path/blob/main/README.md) for more details on the code or play it at <https://word-path.netlify.app/>

(Last update August 2026)

### [Computing Power and Political Power](https://pisanuw.github.io/turkey-study-abroad/)

A UW faculty-led study abroad program in development for Winter 2028, co-directed with Asli Cansunar (Political Science, UW Seattle). Around twenty students spend the quarter in Istanbul taking three co-taught courses that pair a technical skill with a political-economic question: The Technology of Resistance (censorship, throttling, VPNs and Tor, measured with OONI, against the political science of networked collective action), Computational Political Economy of Turkey (OCR, geocoding, and choropleth mapping applied to Ottoman and Republican-era registers to see where public goods actually went), and a Fieldwork Practicum where mixed teams carry one applied project from question to public presentation. Computing students get the political economy, political science students get the command line, and every student does both. The site is four static pages on GitHub Pages with the three draft syllabi, the ten-week arcs, and a shared excursion week in Izmir and Ephesus.

The program is not an AI project, but it is an AI artifact: the site and the draft syllabi were written with Claude. The program still has to be reviewed by both instructors and confirmed by UW Study Abroad, so everything on the site is labeled a working draft and nothing is open for applications yet.

Read the drafts at <https://pisanuw.github.io/turkey-study-abroad/>

(Last update August 2026)

### [Emoji Lingua](https://emoji-lingua.hintwise.org)

Translate English into emoji, and emoji back into English. `I love pizza on a rainy night` becomes 👤 ❤️ 🍕 🔛 🌧️ 🌙; unknown words stay in place rather than disappearing, and a hint under the result tells you how many there were. The dictionary has 18,474 word-to-emoji entries (1,535 of them multi-word phrases) and 4,218 emoji-to-word glosses, generated from the Unicode CLDR annotations and then layered with hand-authored vocabulary: composed entries for abstractions (`democracy` → 🗳️, `justice` → ⚖️), function words that get dropped so the output reads cleanly, and curated overrides so the obvious choice wins (`cat` → 🐱, not 🐈). Phrases match greedily longest-first, so `good morning` → 🌅 rather than 👍 🌅, and a suffix-rule fallback catches forms the generator never materialized. The engine is hybrid: the dictionary is deterministic and always available, while Claude (when an API key is configured) handles context and can read an emoji sequence as a sentence instead of a word list. The AI path always degrades to the dictionary on any error, and the UI labels which engine produced each result, so a model outage cannot break the app. Honest limitation: emoji to English is a gloss, not grammar, so 🐱🍕 gives you `cat pizza`, not `the cat ate pizza`.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/emoji-lingua/README.md) for more details on the code or use it at <https://emoji-lingua.hintwise.org>

(Last update August 2026)

### [Canvas Group Evaluate](https://github.com/pisanuw/canvas-group-evaluate)

A command-line tool that generates a ready-to-deploy Google Form for peer and self evaluations from a Canvas group set. Two Python scripts do all the work: `fetch_roster.py` pulls groups and students from the Canvas API (or reads a CSV/TXT file you supply) and writes `roster.json`; `generate_apps_script.py` turns that into a self-contained Apps Script file you paste into script.google.com and run once. The resulting form uses section navigation to route each student to their own group's rubric, with a configurable Likert block (Technical Contribution, Reliability, Communication, Problem Solving) plus two open-text questions per member. The form is locked to your Google Workspace domain (e.g. `@uw.edu`) so only signed-in students can respond. No web deployment — runs locally whenever the instructor needs to generate a new evaluation form.

See [README](https://github.com/pisanuw/canvas-group-evaluate/blob/main/README.md) for more details on the code.

(Last update May 2026)

### [Mult Streak](https://mult-streak.hintwise.org)

A small multiplication-streak game: you get two factors of 2 to 3 digits and type the product, ten right answers in a row win a crown and lock you out for 24 hours, and one wrong answer resets the streak to zero. Players are anonymous and all game state lives in a signed cookie, so on Netlify the game and the lockout work exactly as they do on Render. The one thing that is not dependable on Netlify is the "player stopped" email to the admin, which needs server-side storage that Netlify Functions do not keep; the Render copy of the same code sends it.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/mult-streak-edge/README.md) for more details on the code or play it at <https://mult-streak.hintwise.org>

(Last update June 2026)

### [Accessibility Lens](https://accessibility-lens.hintwise.org/)

Paste any public URL and see it through four sets of eyes: low vision, color blindness, keyboard-only navigation, and screen reader. The app fetches the raw HTML, runs 11 WCAG 2.1 rules (missing alt text, broken heading structure, low color contrast, zoom disabled, duplicate IDs, unlabelled form controls, and more), and gives a concrete fix for each failure. The signature feature is a screen-reader view that strips all layout and shows the page as the linear stream of roles and text a blind user actually hears — making failures visceral rather than abstract. With an Anthropic API key, Claude rewrites each offending snippet into a corrected one; without it, rule-based fixes still cover every issue. Built as a TypeScript monorepo (React + Vite client, Express server), deployed on Netlify with the API as a serverless function. Built from the `daily-project-ideas` prompt for 2026-05-12.

See [README](https://github.com/pisanuw/claude-built-apps/blob/main/accessibility-lens/README.md) for more details on the code or use it at <https://accessibility-lens.hintwise.org/>

(Last update May 2026)

### [HTML Editor](https://github.com/pisanuw/html-editor)

A lightweight native macOS HTML editor built with SwiftUI, AppKit, and WebKit. Features a split-pane layout with a syntax-highlighted editor on the left and a live `WKWebView` preview on the right that updates automatically as you type. Includes a toolbar with one-click insertion of common tags (headings, bold, italic, links, lists), full file operations (New, Open, Save, Save As), and a status bar showing file path and cursor position. No web deployment — build and run from Xcode.

See [README](https://github.com/pisanuw/html-editor/blob/main/README.md) for more details on the code.

(Last update May 2026)

### [Digital Yusuf](https://ypai.hintwise.org/)

A web app that lets you chat with a digital version of Yusuf Pisan. Built on a knowledge base of 10 structured persona files (~155K characters) covering bio, teaching philosophy, research, communication style, opinions, quirks, and full Substack articles — assembled from 30+ public sources including faculty pages, teaching evaluations, 63+ GitHub repos, Google Scholar, and promotion documents. The entire persona is loaded into the system prompt (no RAG needed at this scale). The digital Yusuf speaks in first person, matching his voice, humor, and opinions. Features streaming responses via SSE, optional Google Sign-In, BYOK (users can supply their own Anthropic API key), an admin dashboard with usage analytics and cost controls, and auto-email of finished conversations. Frontend is React + Vite on Netlify; backend is FastAPI on Render (Docker).

Chat with it at <https://ypai.hintwise.org/>

(Last update May 2026)

### [Daily Project Ideas](https://github.com/pisanuw/daily-project-ideas)

Every morning at 5am, a Claude Code Remote Trigger wakes up, reads five subreddits (r/SideProject, r/sideprojects, r/ProductHunters, r/coolgithubprojects, r/AI_Agents), surfs the web, and commits three new project ideas to a public GitHub repo — prioritizing side projects, teaching tools, classroom assignments, and anything useful for students. By the time I sit down with coffee there is a fresh `YYYY-MM-DD.md` waiting. The repo also stores the full briefing, AI log, and change history so the prompt is version-controlled alongside the output. Read the Substack article [My Cron Job Reads Reddit. The Prompts Are in Git.](https://education2ai.substack.com/p/my-cron-job-reads-reddit-the-prompts) for the thinking behind it.

See [README](https://github.com/pisanuw/daily-project-ideas/blob/main/README.md) for more details on the code or browse the ideas at <https://github.com/pisanuw/daily-project-ideas>

(Last update May 2026)

### [Playful Interactions with AI](https://docs.google.com/presentation/d/e/2PACX-1vR5w8OC78eblbD9sOh3fNz5iK1Zgug63C4458P1lWfRAo_iolN09cCmLTA1Jgvn0WUy-QSmoivTUZmZ/pub?start=false&loop=false&delayms=5000&slide=id.p1)

An opening keynote on how faculty can keep themselves up to date with AI tools and support their students. Covers hands-on examples of using LLMs for teaching, grading, and course content — with a warm, collegial tone aimed at fellow academics. Available in [English](https://docs.google.com/presentation/d/e/2PACX-1vR5w8OC78eblbD9sOh3fNz5iK1Zgug63C4458P1lWfRAo_iolN09cCmLTA1Jgvn0WUy-QSmoivTUZmZ/pub?start=false&loop=false&delayms=5000&slide=id.p1) and [Turkish](https://docs.google.com/presentation/d/e/2PACX-1vQIyaIT3pzrBcvJ0ftY0pKvW5icMDLeuiM21FiVnF-faLxm-Z5w43kvRCdOFm8sfYY8hPu8nnRgSAUi/pub?start=false&loop=false&delayms=3000).

(May 2026)

### [Letter Game](https://letter-category.netlify.app/)

A casual browser word game where you and the computer alternate naming things in a chosen category, one letter at a time from A to Z. Choose from 20 categories (Animals, World Cities, Movies, Mythological Deities, Dinosaurs, and more) or let the game pick at random. You type a word, it's validated against the built-in word list, and the computer picks its own entry (with a Wikipedia image). You get 3 skips per game for tough letters. Built as a pure static site — plain HTML, CSS, and JavaScript with no framework or backend — using the Wikipedia REST API for images and Netlify Forms for word suggestions.

See [README](https://github.com/pisanuw/lettergame/blob/main/README.md) for more details on the code or use it at <https://letter-category.netlify.app/>

(Last update May 2026)

### [PasteMD](https://paste-md.netlify.app/)

A Markdown publishing tool with passwordless authentication. Users sign in via magic link (email), write or paste Markdown, and publish it as a rendered page with a short shareable URL. Posts are stored in Netlify Blobs (no external database required). Authors can manage and delete their own posts from a personal dashboard; admins get a separate panel to view and delete any post across all users. Admins are notified by email whenever a new post is published. Built as a pure static frontend with Netlify serverless functions handling auth (JWT-based), post CRUD, and email delivery.

See [README](https://github.com/pisanuw/pastemd/blob/main/README.md) for more details on the code or use it at <https://paste-md.netlify.app/>

(Last update April 2026)

### Grade Histogram Plotter (offline) {#grade-histogram-plotter}

A lightweight Flask web app for visualizing grade distributions. Paste scores one per line (or upload a file), optionally customize the grade-bucket cutoffs, and get an instant histogram with summary statistics — mean, median, standard deviation, min, max, and per-bucket counts and percentages. Non-numeric entries are tallied in a separate NaN bucket. Includes CSRF protection and rate limiting. Deployed on Render.

See [README](https://github.com/pisanuw/grade-histogram-plotter/blob/main/README.md) for more details on the code. The hosted copy is offline.

(Last update April 2026)

### [UpvoteMe](https://upvoteme.netlify.app/)

A private, unlisted comment-and-voting app. Anyone can create a topic and instantly get two short URLs — one to share with participants, one private admin URL for moderation. Participants post comments (with optional file attachments, up to 5 files × 2 MB each) and upvote or downvote others. No public topic listing exists by design; topics are only reachable via shared URLs. Admins can lock or delete topics. Voting can be restricted to authenticated users (Google OAuth or magic link), in which case the admin can see who voted on each comment. Topics auto-delete after 30 days of inactivity.

See [README](https://github.com/pisanuw/upvote/blob/main/README.md) for more details on the code or use it at <https://upvoteme.netlify.app/>

(Last update April 2026)

### RankMe (offline) {#rankme}

A head-to-head voting app that ranks anything using the ELO rating system. Anyone can create a topic (movies, foods, photos, etc.), add items with optional images, and vote by repeatedly choosing between two randomly matched items. Rankings update in real time after each vote using a variable K-factor ELO algorithm (K=40 for new items, tapering to K=10 for established ones). Sessions are tracked via cookies to prevent repeat matchups in the same browser session. An admin panel at a secret URL allows deletion of topics and items.

See [README](https://github.com/pisanuw/rankme/blob/main/README.md) for more details on the code. The hosted copy is offline.

(Last update April 2026)

### [The AI Grading Paradox](https://docs.google.com/document/d/1NeDP4ELrnfuB2tjqXvEow_BTOVvblJLPH0gmuBuYstQ/edit?usp=drivesdk)

A classroom exercise for CSS 382 Introduction to Artificial Intelligence on how professors should grade homework in an era where AI can complete almost any assignment with near-perfect results. Groups of 5–6 students stress-tested four grading models (VIVA oral defense, GitHub audit, AI-hybrid rubric, and mastery/pass-fail), then designed their own "Ideal Grading Policy." The assignment and a synthesis report of student submissions (created with Gemini) can be found [here](https://docs.google.com/document/d/1NeDP4ELrnfuB2tjqXvEow_BTOVvblJLPH0gmuBuYstQ/edit?usp=drivesdk).

(Completed in April 2026)

### [The AI Learner's Dilemma](https://docs.google.com/document/d/1lJfZw5Zx3tpTuj8mr0k8rhk0bq9OSQmgh9o89tVJy8U/mobilebasic)

A classroom exercise for CSS 382 Introduction to Artificial Intelligence on the ethical dilemma students face when using AI for homework: prioritize learning and risk a lower grade, or prioritize grades and miss the learning opportunity. Groups of 5–6 students analyzed three personas (The Accelerator, The Proxy, The Traditionalist), assessed long-term consequences through the lenses of technical interviews, employer expectations, and academic integrity, then drafted a 5-rule "Personal AI Ethics Protocol." Near-unanimous consensus: The Accelerator is most sustainable, The Proxy is unethical, and a CS degree's value shifts from code-writing to engineering judgment in a world of capable AI. The assignment and a synthesis report of student submissions (created with Gemini) can be found [here](https://docs.google.com/document/d/1lJfZw5Zx3tpTuj8mr0k8rhk0bq9OSQmgh9o89tVJy8U/mobilebasic).

(Completed in April 2026)

### [Ranked Voting](https://ranked-voting.netlify.app/login)

A full-stack ranked-choice voting web app. Admins create contests with multiple candidates, set a number of winners, control voter access via allowed email lists, and optionally randomize option order per voter. Voters submit drag-and-drop ballots. Results are computed using step-by-step Instant Runoff Voting (IRV), showing each elimination round until winner(s) are determined. Built with React + Vite, Tailwind CSS, Supabase (PostgreSQL + Auth), and Netlify serverless functions.

See [README](https://github.com/pisanuw/ranked-voting/blob/main/README.md) for more details on the code or use it at <https://ranked-voting.netlify.app/login>

(Last update April 2026)

### [40 Greatest Innovations – Ordering Game](https://order-cards.netlify.app/)

A web-based card-ordering game where players arrange the 40 greatest innovations of all time in chronological order. Players drag or click cards across a deck, board, and "later" holding area, then press **Check Answers** to receive a final score (no hints during play). Supports drag-and-drop and touch.

See [README](https://github.com/pisanuw/Greatest-innovations/blob/main/README.md) for more details on the code or use it at <https://order-cards.netlify.app/>

(Last update April 2026)

### [ClaudeBot](https://discord.com/oauth2/authorize?client_id=1493464177875091596)

Allows users to ask Claude questions, get Claude to review code, suggest patches via Discord. Users need to use their own Anthropic API key (so I do not have to pay for my students' explorations!)

See [README](https://github.com/pisanuw/claude-discordbot/blob/main/README.md) for more details. You can install it on your own Discord server using [this link](https://discord.com/oauth2/authorize?client_id=1493464177875091596)

(Last update April 2026)

### [MeetMe](https://meetme.hintwise.org/) — Joint Meeting Finder

Allows gathering information from multiple people on their availability, so you can find a common meeting time. You can also set it up to let users "book" you based on your availability. Combination of <https://www.when2meet.com/> <https://calendly.com/> and <https://doodle.com/>

See [README](https://github.com/pisanuw/meetme/blob/main/README.md) for more details on the code or use it at <https://meetme.hintwise.org/>

(Last update April 2026)

### Canvas Accessibility Fixer (offline) {#canvas-accessibility-fixer}

Improves the accessibility score for Canvas pages automatically. Needs a canvas token to access Canvas pages.

See [README](https://github.com/pisanuw/canvas-accessibility/blob/main/README.md) for more details on the code. The hosted copy is offline.

(Last update April 2026)

### TPS - Thermodynamics Problem Solver (offline) {#tps---thermodynamics-problem-solver}

Based on my PhD thesis, starting to recreate the project from scratch.

The hosted copy is offline.

To be completed at a later date!

(Last update April 2026)

### [Grade Statistics](https://github.com/pisanuw/gradeplotter/blob/main/README.md)

An internal project to generate graphs based on grades for each professor, for each course as well as historical data.

See [README](https://github.com/pisanuw/gradeplotter/blob/main/README.md) for more details on the code. Only used locally, so no web deployment.

(Last update April 2026)

### [Bullet Impact Simulator](https://targetbullet.netlify.app/)

A toy project on whether sensors could be used to determine where a bullet has hit on the target.

See [README](https://github.com/pisanuw/bullet/blob/main/README.md) for more details on the code or use it at <https://targetbullet.netlify.app/>

(Last update April 2026)

### [Cloud Games Portal](https://tic-tac-toe-app-857412880660.us-west1.run.app/)

Started with a simple version of Tic-Tac-Toe and ended up adding backgammon and chess as well. Nothing fancy, but was good for learning.

See [README](https://github.com/pisanuw/tictactoe/blob/main/README.md) for more details on the code or use it at <https://tic-tac-toe-app-857412880660.us-west1.run.app/>

(Last update April 2026)

### [Choose Your Own Adventure](https://github.com/pisan382/choose-your-own-adventure/blob/main/README.md)

Starter code for student projects. Students extended this project to create Choose Your Own Adventure authoring tools as well as Choose Your Own Adventure reading platforms.

See [README](https://github.com/pisan382/choose-your-own-adventure/blob/main/README.md) for more details on the code.

(Last update April 2026)

### [StockReptile](https://stockreptile.netlify.app/) - A Chess Playing Web App and Learning Tool

StockFish is the best chess engine out there. StockReptile is my inferior version but much more suited as a learning tool

See [README](https://github.com/pisanuw/notstockfish/blob/main/README.md) for more details on the code or use it at <https://stockreptile.netlify.app/>

(Last update April 2026)

### [Teaching Evaluation Graph Generator](https://pisanorg.github.io/yusuf/graphs/)

This tool automates the extraction of teaching evaluation metrics from historical course evaluation PDFs and visualizes them over time using line graphs.

See [README](https://github.com/pisanorg/yusuf/blob/master/code/README.md) for more details on the code or see my teaching evaluation dashboard at <https://pisanorg.github.io/yusuf/graphs/>

(Last update April 2026)

### [UW Course & Professor Finder](https://uwcourses.netlify.app/)

A web app from UW time schedule data so users can quickly answer:

* Which professor taught a specific course?
* Which courses did a specific professor teach?
* When (quarter and year) was the course offered?

The app supports all three UW campuses — Bothell, Tacoma, and Seattle — with a drill-down UI: select campus → select department → filter by course, professor, quarter, year.

See [README](https://github.com/pisanuw/01shortAIproject/blob/main/README.md) for more details on the code or use it at <https://uwcourses.netlify.app/>

(Last update April 2026)

### [The Algorithmic Professor? AI Ethics in the Classroom](https://docs.google.com/document/d/18IZ7V11PKwUP_kISJSU_7FRxD3sl8xbM8YOyZXdDB20/edit?tab=t.0)

A classroom exercise on what students think of the professors' use of AI in their teaching from generating slides to grading assignments with AI.

The assignment description and the summary report can be found [here](https://docs.google.com/document/d/18IZ7V11PKwUP_kISJSU_7FRxD3sl8xbM8YOyZXdDB20/edit?tab=t.0).

(Completed in April 2026)

### [CS Prof vs Gemini Prompts](https://docs.google.com/document/d/13HNdkUNjgwac0Uwg4OpIAtMr449614Y_x_z3ufXBTzc/edit?tab=t.0)

Previously I had used Gemini to create slides. This time it claimed it cannot create slides. This is a summary of my "discussion" with Gemini trying to understand why it is refusing and trying to figure out a better prompt to get it to do what it had done before. You can read my "discussion" [here](https://docs.google.com/document/d/13HNdkUNjgwac0Uwg4OpIAtMr449614Y_x_z3ufXBTzc/edit?tab=t.0)

(Completed in March 2026)

### [History of AI slides by Gemini Pro](https://drive.google.com/drive/u/3/folders/1prcrEZ3l9a3mb6PLQlIgOamQffSaJZ32)

I asked (guided?) Gemini Pro to create a set of slides on the History of Artificial Intelligence that I plan to use in my CSS 382 Introduction to Artificial Intelligence course in Spring at University of Washington Bothell.

I provided [History of Artificial Intelligence](https://en.wikipedia.org/wiki/History_of_artificial_intelligence) page from Wikipedia as a source. The slides produced by Gemini are [here](https://drive.google.com/drive/u/3/folders/1prcrEZ3l9a3mb6PLQlIgOamQffSaJZ32). I think it did a good job.

(Completed in March 2026)

---

[Yusuf Pisan](https://pisanorg.github.io/yusuf/) | [Computing & Software Systems (CSS)](https://www.uwb.edu/stem/about/divisions/css) | [University of Washington Bothell](https://www.uwb.edu/)
