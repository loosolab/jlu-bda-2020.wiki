## Visualization

### Dependencies

- flask
- flask_cors
- pandas
- os
- [Angular CLI](https://angular.io/) v.11.2.5
- [Node.js](https://nodejs.org/en/) v.12.18.4

### Overview

The Visualization is built with the help of [Angular](https://angular.io/), an application design framework and development platform, built on [TypeScript](https://www.typescriptlang.org/).
Angular creates a progressive web application (PWA), with a frontend written in HTML and a backend in TypeScript. The backend gets the data of the analysis via an [Flask API](https://flask.palletsprojects.com/en/1.1.x/api/) written in python.

### How it works

When the analysis is finished the Flask API and the Angular application are startet.
After the start of the PWA a HTML Request is sent to the Flask API to get the data about what biosources and transcription factors have results to display. This data is returned as a JSON object and the user can select the biosources and transcription factors of the results he wants to display. 
After selecting these, the PWA sends another HTML Request to the API to get the data about the selected results and returns these as JSON object. This object is used by the PWA to create a density scatter plot with historams on the x-axis and y-axis. The density scatter plot contains the ATAC-seq and CHIP-seq scores, the histograms are showing the distribution of these. Also a table containing the weights of the components used in the analysis is created and a 3D contour plot, with the densities of the ATAC-seq and CHIP-seq scores is displayed.