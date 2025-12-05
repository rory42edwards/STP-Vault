# Dashboard
## Clinical Modules
```dataviewjs
const pages = dv.pages("#clinical_modules").sort(p.file)
dv.table(
["Module", "Status", "Phase", "Link"],
pages.map(p => {
    let statusSquare = "";
    let status = p.Status || "not started";
	let phase = p.Phase;
    
    // Create colored square based on status
    if (status === "complete") {
      statusSquare = "🟩"; // Green square
    } else if (status === "in progress") {
      statusSquare = "🟧"; // Orange/Amber square
    } else {
      statusSquare = "🟥"; // Red square
    }
    
    return [p.Module, statusSquare, phase, p.file.link];
})
)
```
## MSc Modules
```dataviewjs
const pages = dv.pages("#msc_modules")
dv.table(
["Module", "Year", "Assignment Deadlines", "Link"],
pages.map(p => {
	let moduleTitle = p.ModuleTitle;
	let year = p.Year;
	let deadlines = p.AssignmentDeadlines;
    
    // Create colored square based on status
    return [moduleTitle, year, deadlines, p.file.link];
})
)
```