# MEAN Stack

ICP 7 covers MEAN Stack, MongoDb, Node.js, and Express.js.  

[How to Use and Create Product](#how-to-use-and-create-product)
* [How to Use Product](#how-to-use-product)
* [How to Create Product](#how-to-create-product)

## How to Use and Create Product
This is a relatively basic library management system where the user can add a new book, update the information as desired, and delete the books from the list. It is relatively user friendly and pretty intuitive to use.

### How to Use Product
The webpage starts off on a home page similar to below.

![Complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Complete.png)

If the user wishes to add information, they would click on the plus button. It will take them to a new page where they must insert the information for all the columns. 

![Add](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Add.png)

When a user wishes to edit the information, they would need to click the title of the book they wish to update, then click the pencil icon. They are free to change the information as desired.

![Edit](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Edit.png)

The Edit is now added onto the page!
![Edit Complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Edit%20Complete.png)

When a user wishes to delete the information, they would need to click the title of the book they wish to delete, then click the trash icon. This will remove the item. 

![Delete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Delete.png)

The entry is now gone!


![Delete Complete](https://github.com/n-edmond/WebMobile-Programming/blob/master/Web/Web%20ICP%207/Documentation/Delete%20Complete.png)

### How to Create Product
Because much of the source code was given, while 3 pages needed editing, I'll focus mainly on the  pages that are most relevant for adding update and delete functionality.

##### book.js
This section is where we will actually call the update and delete functions. 
When updating the information we would need to route the request for information. This can be done using a combination of the the PUT method and mongodb's UpdateOne() method. 

    router.put('/:id',function(req, res, next){
    Book.updateOne(req.body,function(err, post) {
    .........
    }); 

Similarly, delete can be accomplished using a combination of the DELETE and Remove() methods. The syntax would be similar to the code given above. Simply replace the .put and updateOne with the delete and remove methods respectively. Note that the parameters of the remove method would not be the same as what was used for the UpdateOne() method. 

##### book-edit.component.ts
This section will essentially be the area where we would want to track the user input. 

A few sections needed to be edited, mainly the   ngOnInit() and the inclusion of onFormSubmit(form: NgForm) and getBookDetails(id). The getBookDetails function will retrieve the information about the book from the api. It can be accomplished like so:

    getBookDetails(id){ 
    this.api.getBook(id)
      .subscribe(data => {
        console.log(data);
        this.book = data;
    });

The onFormSubmit() acts as a trigger when the user clicks the required icon. It should force the information to update once the user has clicked the icon. It can be accomplished using:

    onFormSubmit(form: NgForm) { // idea taken from your book-create.component.ts section. trying to update the info
    this.api.updateBook(this.route.snapshot.params['id'], form)
      .subscribe(res => {
        const id = res['_id']; // changed to constant
        this.router.navigate(['/book-details', id]).then(r => {});
      }, (err) => {
        console.log(err);
      });
The ngOnInit() method is a way of handling any additional initializations that are needed (i.e having a isbn section). The information desired is generally up to the programmer, however, the general format is included below:

    ngOnInit() { 
    this.getBookDetails(this.route.snapshot.params['id']);
    this.bookForm = this.formBuilder.group({
      isbn: [null, Validators.required],
       ..................
    });
    } 
Finally, we must actually display the information via book-details.component.html. This is done similarly to how we've previously completed .html pages. The programmer can format/design it as desired though it is simpler to use the same style of code that was provided in book-create.component.html page. Feel free to be as creative as you want!


