---
Module: S-DR-R1
Status:
Phase: "1"
tags:
  - clinical_modules
  - rotations/drrp
---
# `=this.Module` Dashboard
## Training Activities
```dataviewjs
const currentFolder = dv.current().file.folder
const assessmentFolder = currentFolder + "/Assessments"
const taFolder = currentFolder + "/Training Activities"
const pages = dv.pages(`"${assessmentFolder}" or "${taFolder}"`)
  .sort(p => Number(p.file.name.replace("TA ","")));

// Create table
dv.table(
  ["Page", "Task", "Status", "Assessor"],
  pages.map(p => {
    let statusSquare = "";
    let status = p.Status || "not started";
    
    // Create colored square based on status
    if (status === "complete") {
      statusSquare = "🟩"; // Green square
    } else if (status === "in progress") {
      statusSquare = "🟧"; // Orange/Amber square
    } else if (status === "iterating with assessor") {
      statusSquare = "🟦"; // Blue square
    } else {
      statusSquare = "🟥"; // Red square
    }
    
    return [p.file.link, p.name, statusSquare, p.Assessor];
  })
);
```
## CBDs, OCEs, and DOPS
```dataviewjs
const currentFolder = dv.current().file.folder
const assFolder = currentFolder + "/CBDs, OCEs, and DOPS"
const pages = dv.pages(`"${assFolder}"`);

// Create table
dv.table(
  ["Page", "Task", "Status", "Assessor"],
  pages.map(p => {
    let statusSquare = "";
    let status = p.Status || "not started";
    
    // Create colored square based on status
    if (status === "complete") {
      statusSquare = "🟩"; // Green square
    } else if (status === "in progress") {
      statusSquare = "🟧"; // Orange/Amber square
    } else if (status === "iterating with assessor") {
      statusSquare = "🟦"; // Blue square
    } else {
      statusSquare = "🟥"; // Red square
    }
    
    return [p.file.link, p.name, statusSquare, p.Assessor];
  })
);
```