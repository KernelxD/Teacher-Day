<a id="readme-top"></a>
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]


<!-- PROJECT TITLE -->
<br />
<div align="center">

<h1 align="center">Teacher's Day Wish Tree</h1>

  <p align="center">
    A wish tree for Vietnamese Teacher's Day, where students hang their thanks for the teachers of Vinschool.
    <br />
    <br />
    <a href="https://vtec-teacher-day.web.app/">
      <img src=".github/readme/visit-button.png" alt="Visit the Wish Tree at vtec-teacher-day.web.app" width="640">
    </a>
    <br />
    <a href="#a-quick-tour">Take the tour</a>
    ·
    <a href="https://github.com/KernelxD/Teacher-Day/issues/new?labels=bug">Report Bug</a>
    ·
    <a href="https://github.com/KernelxD/Teacher-Day/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>


<p align="center">
  <img src=".github/readme/banner.png" alt="The site in three browser windows: the wish tree, the board of every wish, and a wish to Ms. Cao Thị Việt Anh open as a letter" width="880">
</p>


<!-- ABOUT THE PROJECT -->
## About The Project

<p>The Teacher's Day Wish Tree is a Vue 3 web app made by VTEC for Vietnamese Teacher's Day on 20 November. Students wrote wishes to their teachers, and each one hangs on a shared tree as a colored tag. Anyone can open a tag to read the wish as a letter, browse every wish grouped by teacher, or search them all. The wishes are stored in Firebase Firestore, and the site runs on Firebase Hosting.</p>

<p>Students sent <b>171 wishes to 59 teachers and departments</b>. Wishing closed after Teacher's Day, but the tree stays up so everyone can keep reading.</p>

### A quick tour

<table>
  <tr>
    <td width="58%" align="center">
      <img src=".github/readme/letter.gif" alt="Opening a tag on the tree, then stepping forward to a wish for Ms. Cao Thị Việt Anh">
    </td>
    <td width="42%">
      <h3>Every tag is a wish</h3>
      <p>Click any tag on the tree and the wish opens as a letter:</p>
      <ul>
        <li><b>Who it's for</b>: one teacher, several, a whole department, or every teacher at Vinschool</li>
        <li><b>The message</b>, written out on lined paper</li>
        <li><b>Who sent it</b>, signed at the bottom</li>
        <li><b>The arrows</b> step through all 171 wishes in the order they were sent</li>
      </ul>
      <p>To peek without opening, hover over a tag.</p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center"><img src=".github/readme/tree.gif" alt="Hovering over tags on the tree, each showing a card with its wish"></td>
    <td width="50%" align="center"><img src=".github/readme/board.gif" alt="Opening See all and scrolling through the columns of wishes"></td>
  </tr>
  <tr>
    <td valign="top"><b>The tree</b><br>Hover a tag to see who sent it, who it's for and how it starts. When the mouse rests, the cards take turns on their own.</td>
    <td valign="top"><b>Every wish</b><br><b>See all</b> lays out all 171 wishes in columns, one for each teacher or department, with the departments pinned first.</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src=".github/readme/search.gif" alt="Typing a search into Find a wish and the wishes filtering down to 54 of 171"></td>
    <td width="50%" align="center"><img src=".github/readme/preview.jpg" alt="The link preview card, showing 171 wishes sent to teachers"></td>
  </tr>
  <tr>
    <td valign="top"><b>Search</b><br><b>Find a wish</b> searches by name, class, teacher or message as you type. You can also filter by campus or by teacher.</td>
    <td valign="top"><b>Link preview</b><br>A shared link shows a card with the number of wishes, updated each time the site is deployed.</td>
  </tr>
</table>

### Screenshots

<p align="center">
  <img src=".github/readme/screens/tree.jpg" width="430" alt="The wish tree with 171 wishes">
  <img src=".github/readme/screens/letter.jpg" width="430" alt="A wish to Ms. Cao Thị Việt Anh open as a letter">
  <img src=".github/readme/screens/board.jpg" width="430" alt="Every wish in columns by teacher and department">
  <img src=".github/readme/screens/search.jpg" width="430" alt="Searching the wishes">
</p>

<p align="center"><sub>Real wishes from the site's database, captured at 1440 × 900 in Chromium with Playwright.</sub></p>

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [Vue 3](https://vuejs.org/) and [Vue Router](https://router.vuejs.org/)
* [Vite](https://vite.dev/)
* [Firebase](https://firebase.google.com/): Firestore and Hosting
* [GSAP](https://gsap.com/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- CONTRIBUTORS -->
## Top contributors

<a href="https://github.com/KernelxD/Teacher-Day/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=KernelxD/Teacher-Day" alt="contrib.rocks image" />
</a>



<!-- CONTACT -->
## Contact

Live site: [https://vtec-teacher-day.web.app](https://vtec-teacher-day.web.app/)

Project Link: [https://github.com/KernelxD/Teacher-Day](https://github.com/KernelxD/Teacher-Day)

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/KernelxD/Teacher-Day.svg?style=for-the-badge
[contributors-url]: https://github.com/KernelxD/Teacher-Day/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/KernelxD/Teacher-Day.svg?style=for-the-badge
[forks-url]: https://github.com/KernelxD/Teacher-Day/network/members
[stars-shield]: https://img.shields.io/github/stars/KernelxD/Teacher-Day.svg?style=for-the-badge
[stars-url]: https://github.com/KernelxD/Teacher-Day/stargazers
[issues-shield]: https://img.shields.io/github/issues/KernelxD/Teacher-Day.svg?style=for-the-badge
[issues-url]: https://github.com/KernelxD/Teacher-Day/issues
