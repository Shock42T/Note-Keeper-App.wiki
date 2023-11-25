Welcome to the Note-Keeper-App wiki!


Presentation: https://docs.google.com/presentation/d/1fm20BUoAuawbr0BweEHPrkmW_JvOfs4gQRDrJhqbXzI/edit#slide=id.p

HTML: 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Notes with Boxes</title>
</head>
<body>

    <div id="app">

        <div class="box" id="noteTitleBox">
            <h2>Note Title</h2>
            <input type="text" id="noteTitle" placeholder="Enter title...">
        </div>

        <div class="box" id="noteContentBox">
            <h2>Note Content</h2>
            <textarea id="noteContent" placeholder="Enter content..."></textarea>
        </div>

        <button onclick="saveNote()">Save Note</button>

        <div class="notes-list" id="notesList">
            <!-- Notes will be displayed here -->
        </div>

    </div>

    <script src="script.js"></script>

</body>
</html>

 JavaScript:
function saveNote() {
    const title = document.getElementById('noteTitle').value;
    const content = document.getElementById('noteContent').value;

    if (title.trim() !== '' && content.trim() !== '') {
        const note = {
            title: title,
            content: content
        };

        // Save the note to local storage
        saveToLocalStorage(note);

        // Clear input fields
        document.getElementById('noteTitle').value = '';
        document.getElementById('noteContent').value = '';

        // Refresh the notes list
        displayNotes();
    } else {
        alert('Please enter both title and content for the note.');
    }
}

// Function to save a note to local storage
function saveToLocalStorage(note) {
    let notes = JSON.parse(localStorage.getItem('notes')) || [];
    notes.push(note);
    localStorage.setItem('notes', JSON.stringify(notes));
}

// Function to delete a note
function deleteNote(index) {
    let notes = JSON.parse(localStorage.getItem('notes')) || [];
    notes.splice(index, 1);
    localStorage.setItem('notes', JSON.stringify(notes));
    displayNotes();
}

// Function to display saved notes
function displayNotes() {
    const notesList = document.getElementById('notesList');
    notesList.innerHTML = '';

    const notes = JSON.parse(localStorage.getItem('notes')) || [];

    notes.forEach((note, index) => {
        const noteItem = document.createElement('div');
        noteItem.className = 'box';
        noteItem.innerHTML = `
            <h2>${note.title}</h2>
            <p>${note.content}</p>
            <button onclick="deleteNote(${index})">Delete</button>
        `;
        notesList.appendChild(noteItem);
    });
}

// Display existing notes on page load
displayNotes();




function displayNotes() {
    const notesList = document.getElementById('notesList');
    notesList.innerHTML = '';

    const notes = JSON.parse(localStorage.getItem('notes')) || [];

    notes.forEach((note, index) => {
        const noteItem = document.createElement('div');
        noteItem.className = 'note-item'; // Use the note-item class
        noteItem.innerHTML = `
            <h2>${note.title}</h2>
            <p>${note.content}</p>
            <button onclick="deleteNote(${index})">Delete</button>
        `;
        notesList.appendChild(noteItem);
    });
}
CSS:
body {
    font-family: 'Georgia', serif; /* Using a serif font for a more elegant look */
    margin: 0;
    padding: 0;
    background-color: #f7f7f7; /* Lighter background color */
}

#app {
    max-width: 600px;
    margin: 20px auto;
    background-color: #fff;
    padding: 20px;
    border-radius: 12px; /* Rounder corners for a softer look */
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1); /* Softer box shadow */
}

.box {
    width: 100%;
    padding: 20px;
    margin-bottom: 20px;
    background-color: #f9f9f9;
    border: 2px solid #ddd;
    border-radius: 12px;
    text-align: center;
}

input, textarea {
    width: 100%;
    padding: 12px; /* Increased padding for a more comfortable feel */
    margin-bottom: 15px;
    box-sizing: border-box;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 16px;
    color: #333; /* Darker text color */
}

button {
    width: 100%;
    background-color: #6ab04c; /* A greenish color for a more vibrant look */
    color: #fff;
    border: none;
    padding: 12px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold; /* Emphasize the button text */
}

button:hover {
    background-color: #5a9843; /* Darker green on hover */
}

.notes-list {
    max-height: 300px;
    overflow-y: auto;
}

.note-item {
    border: 2px solid #6ab04c;
    border-radius: 12px;
    margin-bottom: 20px;
    padding: 15px;
    background-color: #f9f9f9;
}

.note-item h2 {
    font-size: 24px; /* Larger title font size for emphasis */
    margin-bottom: 10px;
    color: #4b4b4b; /* Slightly darker title color */
}

.note-item p {
    font-size: 18px;
    margin-bottom: 15px;
    color: #555;
}

.delete-button {
    background-color: #e74c3c; /* Reddish color for delete button */
    color: #fff;
    border: none;
    padding: 8px;
    border-radius: 5px;
    cursor: pointer;
}

.delete-button:hover {
    background-color: #c0392b; /* Darker red on hover */
}


