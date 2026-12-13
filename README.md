# Campus Life Super App

A website that helps college students check weather, find sample
campus activities, and organize assignments.

## Links

Website: https://subie-code.github.io/Campus_life_Super_App/

Repository: https://github.com/Subie-code/Campus_life_Super_App

## Technologies Used

HTML, CSS, Bootstrap 5.3.3, JavaScript, localStorage,
Open-Meteo API, Nager.Date API, and GitHub Pages.

## Features and How to Use Them

### Home
View Peosta weather. Click Refresh weather to update it.
If loading fails, the button lets you try again.

### Events
Type search words, choose a category, and click Search.
Click Clear filters to show all activities again.
Expand an event to read its details.

Upcoming U.S. holidays load from Nager.Date.
Click Retry if loading fails.

Campus activities are examples. Check the official school
calendar for actual events and closures.

### Study Tools
Enter 1 to 120 minutes and click Start.
Use Pause to stop temporarily, Start to resume, and Reset
to start over.

Add assignments, check them off, or delete them.
Assignments stay saved in the same browser after refreshing.
They do not sync between devices.

## Project Files

- index.html: home page and weather.
- events.html: activity search and holidays.
- study.html: study timer and assignments.
- css/style.css: custom styling and mobile layout.
- js/script.js: interactive features and API requests.
- images/campus.svg: decorative campus icon.

## Local Setup

1. Clone the repository or download and extract its ZIP.
2. Open the project folder in VS Code.
3. Install the Live Server extension.
4. Right-click index.html and select Open with Live Server.

No build step or API key is needed. Internet access is required
for Bootstrap and the APIs.

## Deployment

1. Save, commit, and push changes to main.
2. Open the repository's Settings, then Pages.
3. Choose Deploy from a branch.
4. Select main and the root folder, then save.
5. Wait for deployment and open the website link above.

## Accessibility and Responsive Design

Each page uses semantic HTML, headings, form labels,
a skip link, and visible keyboard focus.
The campus icon has empty alt text because the site name
beside it already describes the link.

Bootstrap and custom media queries adjust the layout
for smaller screens.

## Final Improvements

No classmates replied to my code review request.
I reviewed the project myself and improved:

- Event-search readability.
- Clear filters.
- Weather descriptions.
- Assignment deletion.
- Text size and mobile layout.
- Project documentation.

## Testing Checklist

- Check all three pages and navigation links.
- Test phone, tablet, and desktop sizes.
- Search for matching and nonmatching events.
- Try both categories and Clear filters.
- Add, complete, and delete assignments.
- Refresh to check saved assignments.
- Start, pause, resume, and reset the timer.
- Check weather and holiday loading.
- Test keyboard navigation and run an accessibility audit.

## Future Improvements

- Add real campus events.
- Add assignment due dates and reminders.
- Save assignments across devices.
- Let students choose another weather location.