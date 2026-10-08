## Class Person
| Person | Patron (inherits class person) | Librarian (inherits class person) |
| -------- | -------- | -------- |
| # id : int <br> # name : string <br> # email : string | - loanIds : vector<int> <br> - holdIds : vector<int> <br> - fineBalance : int | - passwordHash : string <br> - isAdmin : bool |
| + getId() : int <br> + getName() : string <br> + getEmail() : string | + hasOverdue() : bool <br> + canCheckout() : bool <br> + canPlaceHold() : bool <br> + addFine(cents : int) : void <br> + payFine(cents : int) : int | + checkPassword(pw : string) : bool <br> + getIsAdmin() : bool |


## Class Item
| Item  | Book (inherits class Item)  | Video Games(inherits class Item) | Audiobook(inherits class Item) |
| -------- | -------- | -------- | ---------|
| # itemId : int  <br> # title : string  <br> # type : itemType <br> # copies : vector<Copy> <br> holdQueue : dequeue : dequeue<int> | - author : string  <br> - isbn : string <br> - genre : string | - director : string <br> - runtimeMin : int | - platform : string <br> - esrbRating : string | - narrator : string <br> - durationMin : int <br> - author : string|
| + availableCopies() : int <br> + addCopy(c : Copy) : void <br> + enqueueHold(patronID : int) : bool <br> +nextInQueue() : int <br> + describe() : string “vitual” | + describe() : string <br> | + describe() : string | + describe : string | + describe() : string <br> |



## Notes
***
Add any notes here  
