<html>
<body>
<h1>Introduction</h1>
<p>The following user stories should be implemented in the code.  Please work from the top, but if you are working with someone else and you are not pairing, please be aware that some are dependant on the earlier stories being completed.</p>
<p>Please fix the bugs before moving onto the user stories.</p>
<p>Each story has a story point estimation which gives an estimation of how complicated it will be to implement. (NB: This is not the same as the amount of time it will take to implement).

<h1>Definition of Done</h1>

<p>For each item the following things must be completed for the bug or user story to be marked as done.</p>

<ul>
    <li>Acceptance criteria are complete.</li>
    <li>Automated tests run and code coverage is at least 75%</li>
    <li>Final version has been demonstrated to a Kingfisher Engineer (but feel free to move on and demo later if they are busy).</li>
</ul>

<h1>Stories</h1>

<table>
    <tr>
        <th>User Story </th>
        <th>Technical Details </th>
        <th>Acceptance Criteria </th>
        <th>Points</th>
    <tr>
    <tr>
        <td>As a customer I need to be able to move back and forwards through the catalogue so that I can see products I already looked at. </td>
        <td>Implement a 'Previous' button. Similar to the next button should move the catalogue view back one page when clicked.</td>
        <td><ul><li>Previous Button appears to the left of the next button.</li>
                <li>Previous Button has the same colours, font and height as the Next button.</li>
                <li>Clicking the previous button loads the previous item from the catalogue.</li>
                <li>When on the first catalogue item clicking the previous button has no effect.</li>
            </ul>
        </td>
        <td>1 </td>
    </tr>
    <tr>
        <td>As a customer I need to be able to jump to the first product in the catalogue so that I can start looking at products from the beginning again. </td>
        <td>Implement a 'First' button.When clicked it should move the catalogue back to the first item when clicked.</td>
        <td>
            <ul>
                <li>First Button appears to the left of the previous button.</li>
                <li>First Button has the same colours, font and height as the next button</li>
                <li>Clicking the First button loads the first item from the catalogue.</li>
                <li>When on the first catalogue item clicking the First button has no effect.</li>
            </ul>
        </td>
        <td>1</td>
    </tr>
    <tr>
        <td>As a customer I need to be able to jump to the last product in the catalogue so that I can start looking at products from the end. </td>
        <td>Implement a 'Last' button.When clicked it should move the catalogue back to the first item when clicked.</td>
        <td>
            <ul>
                <li>Last Button appears to the right of the previous button.</li>
                <li>Last Button has the same colours, font and height as the next button</li>
                <li>Clicking the Last button loads the last item from the catalogue.</li>
                <li>When on the Last catalogue item clicking the First button has no effect.</li>
            </ul>
        </td>
        <td>1</td>
    </tr>
    <tr>
        <td>As a customer I would like to view the details of my product with the picture on the left and the text on the right so that the view more compact and pleasing to the eye. </td>
        <td>Modify the product details view so that it looks like this: <img src="https://github.com/KfWorkExp/WorkExpMaster/assets/135601378/830202c1-f802-4ee0-b010-3522bde8d0e9"/>
 </td>
        <td>
            <ul>
                <li>The image should be shown to the left of the descriptive text</li>
                <li>The images should all be shown the same size (250px by 150px)The images should have a thin black border (1px) around them.</li>
                <li>The Text describing each item should appear to the right of the picture in two columns.</li>
                <li>The first column should include the name, size and department</li>
                <li>The second column should include.</li>
                <li>The first character after the label colon should appear in capitals (except for the price field).</li>
            </ul>
        </td>
        <td>3</td>
    </tr>
    <tr>
        <td>As a customer I would like to decide how to view the list of products so that I can see them individually, in a list or in a gallery view. (View selector button) </td>
        <td>Add a view dropdown button to the top right of the screen.  It should be placed under the banner and have options for 'Individual', 'List' & 'Gallery'.  When a different item on the button is selected the view should change to the selected type. </td>
        <td><p>Note: This user story has been split, with the implementation of the Gallery and List views being on
            separate stories.</p>
            <ul>
                <li> A dropdown button has been added to the top right of the screen. Underneath the banner, but above the product details.The dropdown should have 3 options</li>
                <li>Individual - When selected this shows the current product details page.</li>
                <li>List - When selected this should show a blank page with the word 'List View' in the middle of it.</li>
                <li>Gallery - When selected this should show a blank page with the word 'Gallery View' in the middle of it.</li>
            </ul>
        </td>
        <td>3</td>
    </tr>
    <tr>
        <td>As a customer I would like to decide how to view the list of products so that I can see them individually, in a list or in a gallery view. (List View) </td>
        <td><p>Implement the functionality for the list view page. It should show a vertical list of all the products. They should appear one beneath the other with in a scrolled list with each row looking like the image below.</p>
            <p>Clicking on the image should switch the view to the Product details page showing the details of the clicked item.</p> 
            <img src="https://github.com/KfWorkExp/WorkExpMaster/assets/135601378/85aaf2f9-7053-4a61-bc5b-ec4577cd9d10" /> 
        </td>
        <td>
            <p>Note: This user story has been split, with the implementation of the Gallery and List views being on separate stories.</p>
            <ul>
                <li>The blank 'list view' page should be replaced with a full implementation of the list view functionality.
                <li></li>A scrollable list of all products should be displayed.The scrolling of the list should not scroll the page banner off the top of the screen.</li>
            </ul>
        </td>
        <td>5</td>
    </tr>
    <tr>
        <td>As a customer I would like to decide how to view the list of products so that I can see them individually, in a list or in a gallery view. (Gallery View) </td>
        <td>Implement the functionality for the gallery view page. It should show a grid of all the product photos. They should appear in rows of 4 within a scrolled list.Clicking on the image should switch the view to the Product details page showing the details of the clicked item.</td>
        <td>
            <p>Note: This user story has been split, with the implementation of the Gallery and List views being on separate stories.</p>
            <ul>
                <li>The blank 'gallery view' page should be replaced with a full implementation of the gallery view functionality.</li>
                <li>A scrollable grid of all product pictures should be displayed.</li>
                <li>There should be 4 pictures in a row.</li>
                <li>Each picture should be (250px by 150px) in size with a 1px black border.</li>
                <li>The scrolling of the list should not scroll the page banner off the top of the screen.</li>
                <li>Hovering the mouse over the picture should display a tooltip with the information about the product in the following format name(size) - £ price</li>
                <li>Clicking the picture should display the product details (aka the 'Individual view') for the clicked product.</li>
            </ul>
        </td>
        <td>5</td>
    </tr>
    <tr>
        <td>As a customer I would like the site to reopen with my previous view so that I can continue browsing where I left off. </td>
        <td>Implement session storage and ensure that the view type (gallery, list, individual) is stored, together with the the product being viewed if the view type is individual.  When the page is closed and reopened it should return to its previous view. </td>
        <td>When closed and reopened the page should show the view type previously shown.If the view type is individual the product previously being viewed should be displayed. </td>
        <td>3</td>
    </tr>
    <tr>
        <td>As a customer I would like to be able to sort the catalogue by price, name and category so that I can find
            what I need quickly. </td>
        <td>Add a dropdown sort button to the right of the view change dropdown.  It should default to 'Name (a..z)'
            and have the values 'Name (a..z)', 'Name (z..a)', 'Category (a..z)',  'Category (z..a)', 'Price
            (high...low)', 'Price (low..high)'.  Changing the value of the dropdown should change the list sort (in all
            views) </td>
        <td><ul>
                <li>There should be a sort dropdown to the right of the change dropdown</li>
                <li>It should be the same height and styling as the view change button, and line up vertically</li>
                <li>The current sort method should be shown on the button</li>
                <li>Clicking the button should show the following options (in this order):  'Name (a..z)', 'Name (z..a)', 'Category (a..z)',  'Category (z..a)', 'Price
            (high...low)', 'Price (low..high)'</li>
                <li>Selecting an item should re-sort the list in the selected order.</li>
                <li>If I leave the page and come back it should remember which sort option I had selected and re-display it.</li>
            </ul></td>
        <td>5</td>
    </tr>
<tr>
        <td>As a customer I would like to be able to filter the catalogue by name so that I can find
            what I need quickly. </td>
        <td>Add a dropdown filter button to the right of the sort dropdown.  It should default to "All"
            and have the unique set of values from the name field in the catalogue (don't hard code this).  Changing the value of the dropdown should filter the list to show only the products with that name (in all views) </td>
        <td><ul>
                <li>There should be a filter dropdown to the right of the sort dropdown</li>
                <li>It should be the same height and styling as the view change button, and line up vertically</li>
                <li>The current filter method should be shown on the button</li>
                <li>Clicking the button should show a list of all values of 'name' from the catalogue, plus an 'All Products' option.</li>
                <li>Selecting an item should filter the list to show only the items with the selected names.</li>
                <li>If I leave the page and come back it should remember which sort option I had selected and re-display it.</li>
            </ul></td>
        <td>5</td>
    </tr>
    <tr>
        <td>As the business owner I want to sell products from a larger catalogue so that I can make more profit</td>
        <td>The larger catalogue and item pictures are in the attached zip file [Big Data.zip](https://github.com/KfWorkExp/WorkExpMaster/files/11815334/Big.Data.zip).  The catalogue should be switched out for the initial one and the pictures added to the images folder.  Check that all functionality previously added still works.
</td>
        <td><ul>
               <li>The new larger catalogue is in use</li>
               <li>All products have a working image</li>
               <li>List mode shows all products from the new catalogue</li>
               <li>Gallery mode shows all products from the new catalogue</li>
               <li>Individual mode allows the users to move through all products in the new catalogue</li>
               <li>Previously added sorts and filters show the new categories added and work correctly</li>
            </ul>
        </td>
        <td>3</td>
    </tr>
</table>
</body>
</html>

<h2>Extra Credit</h2>
<p>First if you made it this far, well done!</p>
<p>If you are looking for something to do can I suggest the following</p>
<ul>
    <li>I am guessing you might have skipped the unit testing.  This is really important.  Check the tests still pass, and then check your coverage gaps and add some in</li>
    <li>Go back through all the stories and check your implementation meets <b>all</b> the acceptance criteria.</li>
    <li>Can you write some additional user stories, for example for editing the catalogue, implementing product reviews and ratings (Ask to be a collaborator and then you can add them to the Wiki)</li>
    <li>Could you improve the styling of the site, its a bit clunky in its default state, how nice can you make it</li>
</ul>
<p> Alternatively, tinker with the code and have some 'off piste' fun, see what you can make it do or just add in anything you like.</p>
<p>If you want to try something completely different see https://www.codingame.com/</p>
