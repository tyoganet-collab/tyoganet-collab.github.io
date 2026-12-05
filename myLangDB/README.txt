User Document
Welcome to My Languages! This app helps you save and practice sentences in different languages.

How Your Data is Saved

Your sentences are stored securely on your device in a special browser feature called local storage. Think of it like a personal notebook that only you can see.

Offline Access: Since your data is on your device, you can use the app and access all your saved sentences even if you are offline.

Privacy: The data is not sent to any external server. This ensures that your information remains private and is not accessible to anyone else.

Important Note: If you clear your browser's history, cookies, or local storage, your saved sentences will be permanently deleted.

Admin Document
This document explains the data storage architecture for the 
My Languages app.

Data Storage Method

The application uses client-side local storage to persist data. 
This method was chosen to provide a simple, privacy-focused solution 
that offers offline functionality without requiring a backend server or 
database.

Location: Data is stored within the user's web browser, accessible 
via the window.localStorage object.

Schema: Sentences are saved as a JSON-formatted string under the 
key 'sentences'. The data is an array of objects, with each object representing a single sentence entry. Each object has the following structure:

id: A unique timestamp used as a primary key.

translations: An array of objects. Each object contains a language 
key (e.g., 'en', 'fr') and a text key with the corresponding translated sentence.

Server-Side Details

There is no server-side component for data storage.
 All create, read, update, and delete (CRUD) operations are performed 
 directly on the client's local storage. This eliminates the need for 
 user accounts, authentication, or a dedicated database.

 Because your data is stored in your browser's local storage, you can't
  back it up automatically like you would with a typical database. 
  However, you can manually back it up by exporting it to a file on your 
  computer.

Here are the steps to do that:

1. Exporting Your Sentences
To back up your data, you need to copy the raw text from your 
browser's local storage.

Open the developer tools in your browser. You can do this by pressing 
F12 or Ctrl + Shift + I (on Windows) or Cmd + Option + I (on Mac).

Navigate to the Application or Storage tab.

In the left-hand menu, find and expand the Local Storage section. 
Click on the URL for your app.

In the main window, you will see a list of key-value pairs. 
Find the key named sentences.

Click on the value associated with the sentences key. 
It will be a long string of text.

Copy this entire text string.

Paste the text into a simple text editor like Notepad (on Windows) or 
TextEdit (on Mac) and save the file with a .txt extension (e.g., sentences_backup.txt).

This file now contains a full backup of all your sentences.

2. Restoring Your Sentences
To restore your data, you'll need to paste the backup text back 
into the local storage.

Open the sentences_backup.txt file you created.

Copy the entire text string.

Open your app and follow steps 1 through 5 from the "Exporting" 
section above to get back to the sentences key in the local storage panel.

Double-click on the value field for the sentences key.

Paste the text you copied from your backup file into this field.

Close the developer tools and refresh the page.

Your sentences should now be restored in the application.

Why a Real Database Might Be Better
This manual backup process works, but it can be cumbersome. 
If you were to build a more robust app, a better solution would be 
to use a real database on a server. A server-side database would allow for:

Automatic Backups: The database provider handles backups for you, so you
 don't have to worry about losing data.

Synchronization: You could access and update your sentences from any
 device, and your data would always be in sync.

Multi-user Functionality: It would be easy to share and collaborate on 
sentence lists with other users.

This approach is perfect for a simple, single-user app, but as your 
needs grow, you might consider migrating to a server-based solution.

What the Speaker Icon Is
The speaker icon is an SVG element, which is a special type of image format that uses code to draw a shape. Instead of loading a separate image file, the browser reads this code to render the icon. This makes the icon scalable without losing quality.

You can find this SVG code inside the <button> tags on lines 54 and 63 of the index.html file.

HTML

<button id="speak-from-btn" class="text-gray-500 hover:text-indigo-600 focus:outline-none">
    <!-- This is the SVG code for the speaker icon -->
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6">
        <path stroke-linecap="round" stroke-linejoin="round" d="M19.114 5.666a1.125 1.125 0 0 1-1.126 1.126H12.604c-.655 0-1.125-.56-1.125-1.126V4.114a1.125 1.125 0 0 1 1.126-1.126h5.384c.655 0 1.125.56 1.125 1.126v1.552ZM12.604 7.917c-.655 0-1.125.56-1.125 1.126v8.438a1.125 1.125 0 0 1 1.126 1.125h5.384c.655 0 1.125-.56 1.125-1.126V9.043c0-.655-.56-1.125-1.126-1.125h-5.384Z" />
        <path stroke-linecap="round" stroke-linejoin="round" d="M21 5.378c-.29-.193-.572-.375-.845-.544a1.868 1.868 0 0 0-2.253-1.074c-.58.19-.947.785-.947 1.411V4.114a1.125 1.125 0 0 0-1.125-1.126h-5.384c-.655 0-1.126.56-1.126 1.126v1.552a1.125 1.125 0 0 0 1.125 1.126H16.63a1.125 1.125 0 0 0 1.125-1.126V5.378Zm-2.615 13.56c-.29-.193-.572-.375-.845-.544a1.868 1.868 0 0 0-2.253-1.074c-.58.19-.947.785-.947 1.411v.151a1.125 1.125 0 0 0 1.125 1.126h5.384c.655 0 1.125-.56 1.125-1.126V19.04c-.004-.326-.145-.632-.387-.845Z" />
        <path d="m11.13 14.88 3.535-3.535m-3.536 0 3.536 3.536m-1.768-1.768h-5.657" />
    </svg>
</button>
The Key Code Attributes
<svg>: This is the main tag that declares the start of the SVG.

viewBox="0 0 24 24": This defines the coordinate system for the icon. Think of it as a 24x24 grid that all the shapes are drawn on.

stroke="currentColor": This is a very useful trick! It tells the icon to use the current text color of its parent element (the button). When you hover over the button, the text-gray-500 class changes to text-indigo-600, and the icon's color automatically changes to match.

<path>: This is the core element that actually draws the shape. The d attribute contains a string of commands that tell the browser exactly where to draw lines and curves.

How to Replace It
Since the icon is just a block of text, you can easily replace it with another SVG.

Find a new SVG: You can search for "speaker SVG icon" on sites like IconFinder or Heroicons.

Copy the code: Copy the SVG code and paste it directly into the <button> element, replacing the existing <svg>...</svg> block.

Use an emoji: For a simpler solution, you could replace the entire SVG block with an emoji like 🔊.

For example, to use an emoji instead, you would change the code to:

HTML

<button id="speak-from-btn" class="text-gray-500 hover:text-indigo-600 focus:outline-none text-2xl">
    🔊
</button>

The <script src="https://cdn.tailwindcss.com"></script> tag is a simple and quick way to add the Tailwind CSS framework to the HTML page.

What it Does
Instead of you needing to install Tailwind and configure it with your project, this line of code pulls a pre-compiled version of the library directly from a Content Delivery Network (CDN).

Content Delivery Network (CDN): A CDN is a globally distributed network of servers. When a user's browser requests the Tailwind script, the CDN delivers it from the server closest to them, which makes the website load faster.

Tailwind CSS: It's a "utility-first" CSS framework. This means it provides a huge set of pre-built CSS classes (like flex, p-6, text-indigo-600) that you can use directly in your HTML to style elements, without having to write any custom CSS yourself.

Why It's Used in the Code
This approach is perfect for simple, standalone web pages like the one I've created. It lets you get all the benefits of Tailwind's styling and responsive design without the complexity of a full development environment.
