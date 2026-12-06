# THE FORGETFUL DECKBUILDER

This is a deckbuilder tool for the fan-made Magic the Gathering format 'Forgetful Fish', based on a hybrid SQL-to-Pandas pipeline model.


# WHAT IT ACTUALLY DOES?

- The FD makes SQL queries selecting the cards from the total Magic the Gathering cardpool on _AllPrintings.sqlite_ (thanks to https://mtgjson.com/)  that matches the criteria of the 'Forgetful Fish' fan-made format rulings you can find on the MTG Wiki: https://mtg.wiki/page/Forgetful_Fish 
- The queries are immediately converted to Pandas Dataframe with the _pd.read_sql_query()_ method, that serves as a bridge between SQLite and Pandas, all compiled together on _VSCode_ (_Visual Studio Code_). Then, the deck card proportions are constructed through Pandas.
- Once the cards are filtered and the proportions are made, the other big step is sampling the cardpools that are variable (in contrast to the cards that are mandatory on all 'Forgetful Fish' decks):
  - First, a capping condition is added first to make that each card doesn't repeat more than four times when being selected. For doing that, each element of each cardpool proportion (the cardpool for non-land cards and the cardpool for the non-basic lands, that are both sampled separately) are repeated four times with NumPy's _np.repeat()_ method, defining a pair of _"expanded cardpools"_.
  - Second, basic lands and non-lands cardpools are sampled WITHOUT replacement with _np.random.choice()_, so for each element, from 1 to 4 copies of it will be selected, successfully preventing for more than four copies to happen.
  - Last, both samples are converted to Pandas Dataframe with Pandas' method _pd.DataFrame()_ and then concatenated with _pd.concat()_ on the variable _df_complete_deck_.
- The deck _df_complete_deck_ is then pasted to the clipboard, deleting index and headers, ready to be pasted on proxy printing weblinks like https://mtgprint.net/ or tested on Magic The Gathering software like _MTG Forge_ (https://card-forge.github.io/forge/).
- A second _Jupyter Notebook_ cell shows a pie chart showing the different cards amount of possible cardpools for each proportion that matches the 'Forgetful Fish' format criteria for being a playable deck.  

# HOW TO USE

- Download the repo on your local working directory.
- Download the "AllPrintings.sqlite" file from https://mtgjson.com/downloads/all-files/ and put it on this directory.
- Click _Windows+R_, write "_cmd_" (without quotes), and on the Terminal, go to the directory where 'forgetfulfish.ipynb' is located and do "_python -m notebook forgetfulfish.ipynb_". The Jupyter Notebook GUI will open on your browser.
- On the GUI upper Menu bar, click _'Run' -> 'Run All Cells'_.
- Ready! Your new deck is copied to the clipboard. You can enter https://mtgprint.net/, paste the contents and click 'Submit'. Alternatively, if you have downloaded MTG Forge software, click on _Classic Mode_ -> _Deck Manager_ -> _New Deck_ -> _'...'_ (At the top right corner) -> _Import From Clipboard_.

# MODEL LIMITATIONS

On some, uncommon cases...
- 'Swan Song' can appear, countering target spell and creating a creature on spell's owner battlefield, but no other creatures than 'Dan-dân' are allowed on this format. _UNPLAYABLE_ card.
- 'Traverse Eternity' can appear, making you draw a card for each historic permanent (Arifacts, Sagas and legendaries) you control. There aren't any historic permanent on 'Forgetful Fish', so you'll draw 0 cards. _TOTALLY USELESS_ card.
- 'Airborne Aid' can appear, that's a card that make you draw a card for each Bird in play. _TOTALLY USELESS_ card on 'Forgetful Fish' because the only creature is 'Dan-dân' and it's 'Fish' type.
- 'Squelch' can appear, that counters target activated ability. Actually _QUITE USELESS_ card here, though some lands have an activated ability that's not a mana ability.
- 'Surge of Brilliance' can appear, making you drawing a card for each spell you've cast this turn from anywhere else other than your hand. _RARELY PLAYABLE_ card, though it works with included 'Flashback' or 'Jump-start' ability cards like i.e., 'Think Twice'.
- 'Thoughtcast' can appear, making you draw two cards for CMC (converted mana cost) = 5 with 'Affinity for artifacts' ability. _PRETTY MANA-EXPENSIVE_ card, taking in mind there's no artifacts on this format.
- Double lands (adding more coloured mana than blue) still appear, though are actually _PLAYABLE_ cards and they all add blue mana too.
- For some reason, 'Stock Up', 'Intrude On The Mind' and other cards similar to 'Fact or Fiction' can appear, though the _"WHERE text IS LIKE '%put into your hand%'"_ SQL filter is not applying. They're fully _PLAYABLE_ cards, though.
- ...some more cards can appear that are not fully playable or totally unplayable.

About the software 'MTG FORGE', this model are not intended to be playable on it, because 'Forgetful Fish' is not implemented (yet. I hope will be, someday!).
