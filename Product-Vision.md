Initial User  Notes:

* assumption for MVP - no need for import decklist feature to be added from moxfeild etc. since this is not a tool for deck building. We only need to use commander info + shared pool cards
* assumption for MVP - Only supporting singleton cards in pool. no multiple of shared cards
* assumption for MVP - Only supporting commander legal cards
* post MVP feature: sorting shared pool cards & pool cards default sorting options for deck details screen
* post MVP feature: sorting list of decks

# Use cases:

## New user creating shared card pool : card by card

* User logs in or is auto logged in and brought to empty dashboard and CTAs
* User hits CTA for adding cards to the shared pool
* User is presented text field with an add card button
    * when writing in text field: there is auto complete suggestions from existing magic cards (image shown? TBD)
    * after a card has been added a list of cards added to pool so far in this session is displayed
    * card should not be able to be submitted without validation
    * Error: duplicate card in pool - msg that card has already been added
    * Error: sever error - error code
* at any time the user can exit the flow through an exit button. They will land on the dashboard now populated with the shared pool. If new cards were added a toast or chip will inform the user that the cards have been added successfully or an error if there is a server side error

## New user creating shared card pool : bulk text format (maybe not MVP - TBD)

* User logs in or is auto logged in and brought to empty dashboard and CTAs
* User hits CTA for adding cards to the shared pool
* User is presented text field with an add card button and a bulk add button - user clicks bulk add button
* User is presented with large text field with instructions on how to format with a disabled (until populated/validated) submit button
    * NOTE: there are a lot of questions here on the behaviour and nature of this form validation
* on submission user is kicked to dashboard with either an error or success message

## User deleting cards from shared pool

* User logs in or is auto logged in and brought to dashboard with a shared pool and CTAs
* User enters shared pool list - cards (just names or images? ) are displayed with little delete icons
* User clicks delete icon on card - card is removed from list unless there is a server error in which case an error message will appear. repeat until done

## New User adding deck with already populated shared pool

* User logs in or is auto logged in and brought to dashboard with a shared pool and CTAs
* Use clicks "add deck"
* Modal(?) appears prompting user to add minimum information about the deck
    * true MVP option: just name and and thumbnail
    * featured MVP option: commander(s) name which will auto populate thumbnail & deck colour identity data
* on successful submission user is prompted to select cards from shared pool with an option to add card cards not in the shared pool
* after cards are successfully added and assigned to the deck, user is kicked to dashboard which now displays the deck and shared pool

## New User adding deck with no populated shared pool

* User logs in or is auto logged in and brought to empty dashboard with CTAs
* Use clicks "add deck"
* Modal(?) appears prompting user to add minimum information about the deck
* on successful submission user is prompted to add card cards to the shared pool which will also be assigned to the current deck
* after cards are successfully added, user is kicked to dashboard which now displays the deck and sharedpool

## User deleting deck

* User logs in or is auto logged in and brought to populated dashboard with CTAs
* User clicks the appropriate deck to view the deck details screen. In that screen there is a remove deck button
* on click - user is prompted to confirm deletion
* after confirmation user is kicked to dashboard

## User prepping a deck for play

* User logs in or is auto logged in and brought to populated dashboard with CTAs
* User clicks the appropriate deck to view the deck details screen. That screen will display what cards from the shared pool are needed
* When user is done they can exit to dashboard

## User prepping two decks for play that don't share cards - feature TBD

* User logs in or is auto logged in and brought to populated dashboard with CTAs
* User clicks the appropriate deck to view the deck details screen. That screen will display what cards from the shared pool are needed. That screen will also display which other decks share no cards from the pool with that deck
* When user can click into deck no.2 detail page from deck no.1
* exit to dashboard
