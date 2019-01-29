## Table of Contents
* [Introduction](#intro)
  * [Overview](#overview)
  * [Assumptions](#assumptions)
* [Features](#features)
  * [Broker](#broker)
  * [Books](#books)  
     * [Creating](#books-create)
     * [Closing](#books-close)
  * [Betting](#betting)
* [Commands](#cmds)

### <a name="intro" /> Intro

#### <a name="overview"/> Overview   
This application is meant serve two purposes.
1. An easy to use, dynamic betting platform not limited in scope to sports betting.
2. A centralized informational tool combining the many esports tournament/competitions with the ability to take bets on   brackets with little effort.   

#### <a name="assumptions"/> Assumptions
The following manual assumes that you've [invited an instance of the bot](https://discordapp.com/oauth2/authorize?client_id=500765700672061450&scope=bot&permissions=0) to your server, or running your own instance with the cloned codebase. 

### <a name="features"/> Features

#### <a name="broker"/> Brokers
A broker is an individual [note : *you*] that is responsible for creating books for others to bet against.    
As a broker you can create books, bet on other's books, and bet against the global tournament brackets.   

To get started as a broker on your discord @ the bot with the command 'setup'
ex: 
``` @jarvis#4685 setup.```

You will receive a DM from jarvis that resembles : 
```
You're now a registered broker!    
                *Username*   : textfoo    
                *Broker Id*  : 5c4f88ac2028df0e34a6fe0c    
                *Wallet Bal* : $3000    
```
#### <a name="books"/> Books
Books are the mechanism in which brokers keep track of the open bets broker's have and who's bet on them. 
A book contains the text (or title) of the book, odds, created, and any tags.  

To see what books are open on your server send jarvis the command :    
```
@jarvis#4685 show books
```

Jarvis will DM you with the books that are available for betting on the server. 
```
------------------
Id : 5c4f88be2028df0e34a6fe0d,
Text : Testing,
Odds : 3/1,
Created : Mon Jan 28 2019 16:57:02 GMT-0600 (Central Standard Time)
------------------------------
------------------
Id : 5c4f890b2028df0e34a6fe0e,
Text : Testing 2,
Odds : 2/3,
Created : Mon Jan 28 2019 16:58:19 GMT-0600 (Central Standard Time)
------------------------------
```

##### <a name="books-create"/> Create
To create a book all you need to do is specify text and odds.

```
@jarvis#4685 create book 'Bet against me!' odds 3/2
```
Jarvis will response in the channel with the book's id. 

```
@jarvis Book 5c4f890b2028df0e34a6fe0e has been created.
```

For easier search you can add tags to your book to let other's search for it.

```
@jarvis#4685 create book 'Bet I wont!' odds 3/2 #random #misc
```
##### <a name="books-closing"/> Closing
Closing a book allows the bookmaker to payout their bettors or themselves for a particular book. 

##### <a name="books-closing-broker"/> Broker Wins
Lets say that two people have taking action against our 'Bet I wont!' Book from above. 
Alice and Bob have both bet $100 that you wouldn't, but you did. In this event you can close the bet and pay yourself out...

```
@jarvis#4685 close book '5c4f890b2028df0e34a6fe0e' payout broker 
```

Jarvis will DM you a closing confirmation 


#### <a name="betting"/> Betting

### <a name="cmds"/>Commands