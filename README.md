# MT2-LABEXAM — Student Record Management Application

Solution for **MT2 Lab Examination (Set E)**, Full Stack Development: Web Designing Workshop-3.

## Technologies
- Node.js (ES modules)
- Express.js
- MongoDB / mongosh

## Project structure

```text
MT2-LABEXAM/
├── .gitignore
├── package.json
├── README.md
├── expressApp.js
├── students.mongodb.js
└── screenshots/
    └── .gitkeep
```

## Part A — Express REST API

### Setup and start

Install Node.js, open a terminal in this project directory, and run:

```bash
npm install
npm start
```

Expected terminal message:

```text
Express Server running at http://localhost:4000
```

Open these HTML routes in a browser:
- http://localhost:4000/
- http://localhost:4000/about

### API endpoints

| Method | URL | Purpose |
|---|---|---|
| GET | `/students` | Get all students |
| GET | `/students/count` | Get total student count |
| GET | `/students/:id` | Get one student |
| POST | `/students` | Add a student |
| PUT | `/students/:id` | Update student details; ID remains unchanged |
| DELETE | `/students/:id` | Delete a student |

### Sample POST body

In Postman, choose **Body → raw → JSON**:

```json
{
  "id": 4,
  "name": "Tanya Arora",
  "department": "IT",
  "city": "Delhi",
  "marks": 73,
  "attendance": 81
}
```

Successful creation returns HTTP **201**. Missing fields or invalid marks return **400**; duplicate IDs return **409**. A missing student returns **404**.

### Sample PUT body

Send to `PUT http://localhost:4000/students/1`:

```json
{
  "city": "Noida",
  "marks": 85,
  "attendance": 90
}
```

Only the supplied fields are updated. Any `id` in the request body is ignored so the student's ID cannot change.

## Part B — MongoDB queries

1. Start your MongoDB server (if using a local installation).
2. Open `mongosh`.
3. Open `students.mongodb.js` and run the commands in order, or paste its contents into `mongosh`.
4. Run the initial `insertMany()` setup only once for a fresh `collegeDB.students` collection.
5. Run Q5 through Q9 in order, as required by the question.

The script includes:
- Q5: insert Kabir Anand and list IT students
- Q6: find marks from 60 through 90 inclusive, showing only name and marks
- Q7: filter CSE/ECE students with attendance at least 70 and sort marks descending
- Q8: add 5 marks to IT students and add `topper` using `$addToSet`
- Q9: one `bulkWrite()` containing insert, increment, upsert, and delete operations

## Git and GitHub submission

Create an **empty** GitHub repository named `MT2-LABEXAM`. Then run these commands from this folder (replace `<username>` with your GitHub username):

```bash
git init
git add .gitignore package.json package-lock.json
git commit -m "Initial project setup"

git add expressApp.js
git commit -m "Add Express student records API"

git add students.mongodb.js
git commit -m "Add MongoDB queries"

git add README.md screenshots
git commit -m "Add documentation and screenshots"

git branch -M main
git remote add origin https://github.com/<username>/MT2-LABEXAM.git
git push -u origin main
```

If `package-lock.json` is not present yet, run `npm install` first; it will generate the lock file.

## Screenshots to capture for submission

Save your own actual screenshots in `screenshots/`:
1. Running Express server terminal
2. `/` welcome HTML page
3. `/about` HTML page
4. Postman GET `/students`
5. Postman POST `/students` success
6. Postman PUT `/students/:id` success
7. Postman DELETE `/students/:id` success
8. One error response (for example, a missing student or invalid JSON)
9. MongoDB output for each of Q5, Q6, Q7, Q8, and Q9

The screenshots folder contains a `.gitkeep` file so Git can track the folder before you add your screenshots.
