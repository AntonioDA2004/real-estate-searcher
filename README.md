# Real Estate Searcher  

This is an Angular project that demonstrates key functionalities, including:  

- 🔍 **Search by Location** – Users can filter results based on location.
- 🗄 **Static JSON Data Handling** – The project fetches property listings from a local JSON file (`src/assets/db.json`) for seamless static deployment.
- 📝 **Form Integration** – A functional form with client-side validation is included for user interaction.

## 🌐 Live Demo

Check out the live application deployed on GitHub Pages:  
👉 **[https://antonioda2004.github.io/real-estate-searcher/](https://antonioda2004.github.io/real-estate-searcher/)**

## 🚀 Features  

✅ Search functionality with location-based filtering.  
✅ Dynamic property listing and detail views powered by a static JSON dataset.  
✅ Form validation with error messages for invalid or empty inputs.  
✅ A form to simulate user input collection and process submissions.

## ⚙️ Prerequisites

Before running the project, ensure you have the following installed:

### Node.js and npm
Install Node.js (which includes npm) by downloading it from [Node.js official website](https://nodejs.org/).

### Angular CLI
Install Angular CLI globally using npm:
`npm install -g @angular/cli`

### JSON Server (optional)
Install JSON Server globally using npm:
 `npm install -g json-server`

### Troubleshooting
If you're getting an `UnauthorizedAccess` error when using `npm`, you can run the following command:
`Set-ExecutionPolicy RemoteSigned –Scope Process`


## 🛠 Installation  

1. Clone this repository:  
   `git clone https://github.com/AntonioDA2004/real-estate-searcher.git`  
   `cd real-estate-searcher`
   
2. Install dependencies:  
   `npm install`

3. Run the development server:  
   `ng serve`  

4. Open in browser:  
   `http://localhost:4200`  

## 🏗 Tech Stack  

- **Angular** 
- **TypeScript**  
- **GitHub Pages & GitHub Actions** for automated CI/CD deployment
  
## 📂 Project Structure  

```
real-estate-searcher/
├── .github/
│   └── workflows/
│       └── deploy.yml              # GitHub Actions deployment workflow
├── src/
│   ├── app/
│   │   ├── details/                # Details component
│   │   ├── home/                   # Home component
│   │   ├── housing-location/       # Housing location component
│   │   ├── app.component.css       # Component styles
│   │   ├── app.component.html      # Component HTML file
│   │   ├── app.component.ts        # Root component logic
│   │   ├── app.config.ts           # App configuration
│   │   ├── housing.service.ts      # Service for housing data
│   │   ├── housinglocation.ts      # Model for housing locations
│   │   └── routes.ts               # Application routes
│   ├── assets/
│   │   └── db.json                 # Static JSON dataset
│   ├── favicon.ico                 # Favicon icon
│   ├── index.html                  # Main HTML file
│   ├── main.ts                     # Entry point of the app
│   └── styles.css                  # Global styles
├── angular.json                    # Angular configuration
├── db.json                         # Root JSON database (for optional json-server use)
├── package-lock.json               # Lock file for dependencies
├── package.json                    # Dependencies & scripts
├── tsconfig.app.json               # TypeScript configuration
└── tsconfig.json                   # TypeScript base configuration
```

## 📌 Usage  

- Use the **search bar** to filter results by location.  
- Click **Learn More** on any property card to view full details and submit an application form.
- The app fetches data directly from `assets/db.json`, allowing it to run both locally with `ng serve` and statically on GitHub Pages without requiring a separate backend server.

## 🗄 Data Structure

The application reads property listings directly from `src/assets/db.json` by default.

Example `db.json` structure:

```json
{  
  "locations": [
     {
         "id": 0,
         "name": "Acme Fresh Start Housing",
         "city": "Chicago",
         "state": "IL",
         "photo": "https://angular.dev/assets/images/tutorials/common/bernard-hermant-CLKGGwIBTaY-unsplash.jpg",
         "availableUnits": 4,
         "wifi": true,
         "laundry": true
     }
  ]
}  
```

## 🔗 Optional JSON Server

If you wish to switch `HousingService` back to a local mock REST API, run `json-server` against the root `db.json` file in a separate terminal in parallel with `ng serve`:

`json-server --watch db.json --port 3000`

## 🤝 Contributing  

Feel free to submit issues, pull requests, or suggestions!  

## 📜 License  

This project is licensed under the MIT License.  
