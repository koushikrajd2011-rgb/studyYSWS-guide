# An awesome guide to a project
When talking about a **project**, we mean **study - related projects.** 
This guide will walk you through a basic project you can make - a *Study-To-Do List* Trust the process. By the end of this guide, you'll have a fully working webpage where users can add, complete and delete study tasks. 

Don't worry if you've never built a website before. This guide is written for beginners and explains each step as clearly as possible. You don't need any previous experience apart from a basic understanding of how to create files and type code into a code editor. It will be fun when you make it! And make sure to customize it and add anything you like at the end.

##  1. Create the files
Before writing any code, create three files inside the same project folder.
```
Your website Name/
│── index.html
│── style.css
└── script.js
```

-   `index.html` contains the structure of the webpage,
-   `style.css` used for styling purposes,
-   `script.js` contains the JavaScript that makes the webpage interactive.

Think of it like building a house. HTML is the structure of the house, CSS is the paint, furniture and decorations, while JavaScript is the electricity that makes things work. If everything was written in one file, it would become difficult to read and edit as your project grows. By keeping each language in its own file, you can easily find the code you want to change without affecting everything else. As you begin creating larger websites, this organisation becomes even more important because a project could contain hundreds or even thousands of lines of code.

### Understanding file extensions

If you are confused about your file names - 
-   `.html` means an HTML document.
-   `.css` means a stylesheet.
-   `.js` means JavaScript.

Lots of beginners don't actually know why files end differently. These endings are called **file extensions**. A file extension tells your computer what type of file it is and which program or language it belongs to. - **`.html`** stands for **HyperText Markup Language**. This is where you build the structure of your webpage using headings, buttons, text boxes and other HTML elements. - **`.css`** stands for **Cascading Style Sheets**. This file controls how your webpage looks by changing colours, fonts, spacing, sizes and many other design features. - **`.js`** stands for **JavaScript**. This file contains the code that makes your webpage interactive. It allows users to click buttons, enter information and update the webpage without manually editing the HTML.
 v
----------

##  2. Starting with a code editor
Have  an editor application to code with. You should be able to track your time for progression. Now, let's start with the basic fundamental block of codes. This is html and loads of stuff made with html start off like this. 
```
html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Study To-Do List</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <script src="script.js"></script> (This links html to javascript file)

</body>
</html>
```
This is how the structure looks, put this in your html editor. These are tags which has code content inside them. The `meta name` tag fits the website content into any size of a laptop, and the link tag links html to css (where we design the webpage). And if if we look at the `link` and `script` tag, it connects the html with css and js (javascript), this is how all three files communicate with each other.

But wait....Why do we need this code? What is the use of meta name and other tags? Because this acts as a skeleton to your wepage. Imagine trying to build a house without first constructing the frame. The walls, roof and furniture would have nowhere to go. HTML works in a similar way. Before adding headings, buttons or images, the browser first needs a document structure so it knows where everything belongs. As you continue learning web development, you'll notice that almost every HTML file starts with this exact layout because it has become the standard across the web.

The browser reads this structure from top to bottom to understand how to display your webpage correctly. Without it, your webpage may not work as expected or some features may not be recognised properly.

##  3. Making the html content
In this section, we will be making the layout for the page. Here we will use a tag called the `div` tag, it seperates the content you put into a div tag, and there can be many such tags in html.
```html
<div class="container">
    <h1>Study To-Do List</h1>
    <input type="text" id="taskInput" placeholder="Enter a study task">
    <button onclick="addTask()">Add Task</button>
    <ul id="taskList"></ul>
</div>
```
Here, the `div` tag has a class attribute which is used so that the content inside the `div` can be recognised in the CSS file for styling. The class name `container` is linked to the `.container` selector in the CSS file, allowing you to customise the appearance of this section of the webpage.The input tag creates a text box where the user can type in a study task. The `type="text"` tells the browser that this input is for text. The `id` is used so JavaScript can identify the input box later, and the `placeholder` displays a short message inside the input box before anything is typed, like the google search bar.

The button tag creates a button that the user clicks to add a task. The `onclick` attribute tells the button to run the `addTask()` function from the JavaScript file whenever it is clicked.

Lastly, the `ul` tag stands for unordered list. This is where every task that the user adds will be displayed. It starts off empty but dont worry, you are on the right track. It is because javascript hasn't been made yet!

## 4. Make it beautiful!
Now that we have created the layout, it is time to make it look more presentable using CSS, and more cooler. While HTML is responsible for creating the structure of a webpage, CSS is responsible for deciding how everything looks. Without CSS, your webpage would simply be plain and boring, and sure nobody likes to be bored. CSS allows you to change colours, fonts, spacing, sizes, borders and much more. 

Create a file called style.css. Make sure it is in the same folder as your html file so it would work. In CSS, you can arrange the postition of the parts of the webpage and customize it with colors and shapes etc. You are free to use any type of design you prefer - it's your choice. But if you are new then refer below to the code 

```css
body{
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
}

.container{
    width: 400px;
    margin: 50px auto;
    background-color: white;
    padding: 20px;
    text-align: center;
    border-radius: 8px;
}

h1{
    color: #333;
}

input{
    width: 70%;
    padding: 8px;
}

button{
    padding: 8px 12px;
    cursor: pointer;
}

ul{
    list-style: none;
    padding: 0;
    margin-top: 20px;
}

li{
    background-color: #e8e8e8;
    padding: 10px;
    margin-top: 10px;
}

.done{
    text-decoration: line-through;
    color: gray;
}
```

The `body` selector changes the overall appearance of the webpage by setting the font and giving the page a light grey background. The `.container` selector styles the main box that holds all the content. It sets the width, centres it on the page, adds spacing inside the box, and rounds the corners. If you are wondering why container, check the html file and look for the div tag with class name. This is how CSS and html connect certain parts of the webpage.

The `h1` selector changes the colour of the heading. The `input` selector makes the text box wider and adds padding so it is easier to type into. The `button` selector adds padding and changes the mouse cursor into a pointer when hovering over the button.

The `ul` selector removes the default bullet points and spacing from the list. The `li` selector styles each task by giving it a background colour, spacing and margin between each task. Lastly, the `.done` class is used when a task has been completed. It crosses out the text and changes its colour to grey (feel free to change color from grey to any!).
Since you have seen the css code above, don't be afraid to experiment with the values. Programming is all about trying different things to see what happens. For example:

-   Change `background-color` to another colour.
-   Increase the `width` of the container.
-   Change `font-family` to another font.
-   Increase the `border-radius` to make the corners rounder.
-   Add a `border` around the container.
-   Change the button colours using `background-color`.

## 5. Adding Interactivity
Now is the interactive part. JavaScript is what makes a webpage interactive. HTML creates the structure, CSS makes it look good, and JavaScript allows the webpage to respond to the user's actions. Without JavaScript, clicking the **Add Task** button would do nothing because the webpage would not know what should happen when it is clicked., look at the code - 

```javascript
function addTask(){
    let task = document.getElementById("taskInput").value;
    if(task == ""){
        alert("Please enter a task.");
        return;
    }

    let li = document.createElement("li");
    li.innerHTML = task +
    ' <button onclick="doneTask(this)">Done</button>' +
    ' <button onclick="deleteTask(this)">Delete</button>';
    document.getElementById("taskList").appendChild(li);
    document.getElementById("taskInput").value = "";
}

function doneTask(button){
    button.parentElement.classList.toggle("done");
}

function deleteTask(button){
    button.parentElement.remove();
}
```

The first function, `addTask()`, runs whenever the **Add Task** button is clicked. Functions are reusable blocks of code that only run when they are called. In this project, the button calls `addTask()` using the `onclick` attribute. This helps organise your code because instead of writing everything directly inside the HTML, the instructions are stored neatly inside a JavaScript function. It first gets the text entered into the input box. If the input is empty, an alert message appears and the function stops running.

If the user has entered a task, JavaScript creates a new list item (`li`). It then places the task text inside the list item and adds two buttons named **Done** and **Delete**. The completed task is then added to the unordered list using `appendChild()`. Finally, the input box is cleared so the user can type another task.

The `doneTask()` function is used when the **Done** button is clicked. It adds or removes the `.done` CSS class from the task, which places a line through the text to show that the task has been completed.

The `deleteTask()` function runs when the **Delete** button is clicked. It simply removes that task from the list.

##  6.Want an icon beside your web title on the tab?
This part is where you can add an image called *favicon* beside your webpage title on the browser tab. A favicon is the small icon displayed on a browser tab next to your webpage's title. It helps give your website its own identity and makes it unique. It is optional, but if you want to add a favicon, use this code below,
```
<link rel="icon" href="yourImageHere.png">
```
This code adds a cool picture you have choosed on the browser tab. It now appears whenever you open this project. Although favicons are optional, they are actually used by almost every well-known and professional website. They help users quickly recognise your website when they have multiple browser tabs open. 

## 7. Running the project
Once you have saved all three files (`index.html`, `style.css` and `script.js`) inside the same folder, open that file `index.html` file in your web browser.

You should now be able to:
- Type a study task into the input box.
- Click **Add Task** to add it to the list.
- Click **Done** to mark a task as completed.
- Click **Delete** to remove a task from the list.

Run the project, this is how the website would work - 
```text
User types a study task
        │
        ▼
HTML provides the input box
        │
        ▼
JavaScript reads the text entered
        │
        ▼
JavaScript creates a new task
        │
        ▼
CSS automatically styles the task
        │
        ▼
The task appears on the webpage
```

If it works, there you go, congratulations! You made your study-based project. Now your choice has come to whether  you can customize to your heart's content and make it much better.

Challenge Time! , Do it yourself! - 
- **Clear All** - Add a button that removes every task from the list at once. 
- - **Task Counter** - Display how many study tasks are currently in the list. 
- - **Press Enter to Add** 
- - Instead of clicking the **Add Task** button, allow users to press the **Enter** key on their keyboard to add a new task.

You are done. But you can't submit it as your own work! Make your own project, you can Google if you are new, because you are learning. You can research and type out your own code. But then, use of AI is not allowed, make a project that you can say it's completely made by you! 

Looking for ideas? Make a stopwatch/timer or a 3D model which students can actually use for their stationery. Making your project doesn't need to be only about software. Make your projects using CAD and hardware. Make fun and useful study based projects and help peers around the world. Good luck!
