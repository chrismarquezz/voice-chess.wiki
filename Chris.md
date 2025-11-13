# 09/12

I decided that I would use Swift and Xcode to build this project. While I have worked with React and creating chess in JavaScript is quite easy using preexisting libraries, I figured that using a new technology would be great for my learning and would open me to more tools and experiences. I also want to try my hand at a role at Apple, and figured using these technologies would look best. I spent some time searching for chess repos that already existed for Swift, and there are only a few. I used ChessboardKit and ChessKit to create a chessboard with working pieces and a game with legal moves. Then, I used the SpeechRecognizer which was built by Apple to transcribe the speech into text. Then using regular expressions I converted the text into moves and those moves would then be played out on the board.

After doing this, I realized I didn't want to use an existing chess library, and that I wanted to build the chessboard and chess rules by myself to make it mine. So, I completely wiped that code and started from scratch. Right now, I have a chessboard with the correct notation. For the pieces I'm using USCF images which are open for use. I'm able to make moves right now, but things such as turns or legal moves don't actually exist. Basically I can just drag and drop pieces onto squares.

This upcoming week, I am going to get legal moves working and implement turn based movement. Once that is working, I will try to use the SpeechRecognizer and regular expressions as I did before.

jdob: ✅ 

# 09/19

I went back on trying to create my own chess engine and chessboard and decided to just stick with the library. Right now, I have a menu page with a play button, and when the user presses on the button it takes them to the board. There are four buttons: listen, stop, reset, and flip. Instead of having to say "e2 to e4" now, the user can just say "e4" (which is how it normally is in chess). When moving pawns, only the target square needs to be said. I also implemented recognition for other pieces, such as "Knight f3" and "Bishop c4". There is also now a confirmation before moving where the user must say "yes" after it is prompted. Also, both checks and checkmate are announced when appropriate (but never at the same time, it will only say checkmate).

This upcoming week, I want to set up castling to both the king and the queenside. Right now to castle kingside as white, the user has to say "King g1", which is awkward and also just not how the standard algebraic notation is for castling. I also need to look into implementing draws.

jdob: ✅

# 09/26

At this point, I have almost all of the basic chess features implemented. Castling, promotions to a specific piece, and checkmate are all implemented. I have 3/4 possible draw possibilities implemented (draw by agreement isn't included in the 4, since there is no point in such a feature even though it is a real thing). I also have a pop-up message that pops up when the game is over, and also tells the user in what manner the game ended (Checkmate, stalemate, etc).

I need to implement draw by three-fold repetition, so if the same position occurs 3 times in a game, the game will end in a draw. Aside from actual chess gameplay, I want to improve the move confirmation and improve the UX of listening. I'm thinking of either implementing a hold-to-speak feature, or just having it constantly listen for moves instead so that there are less buttons needed to press. I also want to give the user an option to play against a bot instead of another person, so I have to figure out how to implement Stockfish into the application and allow the user to play against varying difficulty levels. Additionally, I want to add a settings feature so the user can have more options to optimize their experience to their liking. Some settings examples I can think of are sound on moves being on or off (if I implement sounds), a dark mode, changing the theme of the board and pieces, having the board flip depending on whose turn it is, allowing it to always listen or having it be a button, and more possibilities as I think of them. 

Also, improving the speech recognition and listening is a thing I am working on throughout the entirety of the project.

By next week, I hope to have the user be able to play against a bot. That is a top priority for me right now. 

jdob: ✅ 
"just having it constantly listen for moves instead so that there are less buttons needed to press" - This would be an interesting exploration, even if the end result is "can't get it to work". Maybe a keyword like the "Hey Siri" or "Alexa" to tell it when you're making a move.

# 10/03

This past week, I changed the flow of the app. Now the old menu screen is a loading screen and once it "loads" it opens to a play tab. I added two play modes, playing vs a bot and playing locally. I integrated Stockfish into the app so now the user can play against a bot. I also added a profile section that I'm thinking about implementing. I also added a setting to change the piece styles. And, I finally implemented a draw by threefold repetition.

I want to focus on improving the listening feature as a top priority now.

jdob: ✅ 

# 10/10

I already know that I won't be getting anything done this week since midterms have been killing me. I didn't think my worst midterm week would come as a senior, but here we are. Over this weekend and in the first few days of break I plan on working on this a ton so I'm excited for that.

jdob: ✅ 

# 10/17

_Fall Break, no status needed_

# 10/24

I removed the click to listen feature. Now when a game loads up, it automatically listens from the jump. This helps it be more accessible because the whole point is to be able to play without hands. I'm currently trying to edit the bot to play more to its difficulty, which is a problem right now. It's either way too easy, or plays perfectly.

jdob: ✅ 

# 10/31

I didn't get as much done this week as I would have liked, but I tried to optimize the listening and make the experience as smooth as possible. That is the main focus for me right now, since I have the chess rules and other stuff in place. I also am still adjusting the difficulties of the bots.

jdob: ✅ 

# 11/07

# 11/14

# 11/21

# 11/28

_Thanksgiving Break no status needed_

# 12/05