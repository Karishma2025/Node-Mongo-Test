// server.js
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const path = require('path');

const app = express();
const PORT = 3000;

// Middleware
app.use(bodyParser.urlencoded({ extended: true }));
app.use(bodyParser.json());
app.use(express.static('public'));

// MongoDB Connection
mongoose.connect('mongodb://localhost:27017/personDB', {
  useNewUrlParser: true,
  useUnifiedTopology: true
});

const db = mongoose.connection;
db.on('error', console.error.bind(console, 'connection error:'));
db.once('open', () => {
  console.log('Connected to MongoDB');
});

// Person Schema
const personSchema = new mongoose.Schema({
  name: { type: String, required: true },
  age: { type: Number, required: true },
  gender: { type: String, required: true, enum: ['Male', 'Female', 'Other'] },
  mobile: { type: String, required: true }
});

const Person = mongoose.model('Person', personSchema);

// Routes

// GET /person - Display list of people
app.get('/person', async (req, res) => {
  try {
    const people = await Person.find();
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>People List</title>
        <style>
          body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
          h1 { color: #333; }
          table { width: 100%; border-collapse: collapse; background: white; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
          th, td { padding: 12px; text-align: left; border-bottom: 1px solid #ddd; }
          th { background-color: #4CAF50; color: white; }
          tr:hover { background-color: #f5f5f5; }
          .btn { padding: 8px 16px; margin: 2px; text-decoration: none; border: none; cursor: pointer; border-radius: 4px; }
          .btn-edit { background-color: #2196F3; color: white; }
          .btn-delete { background-color: #f44336; color: white; }
          .btn-add { background-color: #4CAF50; color: white; display: inline-block; margin-bottom: 20px; }
          .actions { display: flex; gap: 5px; }
        </style>
      </head>
      <body>
        <h1>People Directory</h1>
        <a href="/person/create" class="btn btn-add">Add New Person</a>
        <table>
          <tr>
            <th>Name</th>
            <th>Age</th>
            <th>Gender</th>
            <th>Mobile</th>
            <th>Actions</th>
          </tr>
          ${people.map(person => `
            <tr>
              <td>${person.name}</td>
              <td>${person.age}</td>
              <td>${person.gender}</td>
              <td>${person.mobile}</td>
              <td class="actions">
                <a href="/person/edit/${person._id}" class="btn btn-edit">Edit</a>
                <a href="/person/delete/${person._id}" class="btn btn-delete">Delete</a>
              </td>
            </tr>
          `).join('')}
        </table>
      </body>
      </html>
    `);
  } catch (err) {
    res.status(500).send('Error retrieving people: ' + err.message);
  }
});

// GET /person/create - Display form to create person
app.get('/person/create', (req, res) => {
  res.send(`
    <!DOCTYPE html>
    <html>
    <head>
      <title>Create Person</title>
      <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
        .container { max-width: 500px; margin: 0 auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        h1 { color: #333; }
        .form-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 5px; color: #555; font-weight: bold; }
        input, select { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 4px; box-sizing: border-box; }
        .btn { padding: 12px 24px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
        .btn-submit { background-color: #4CAF50; color: white; }
        .btn-cancel { background-color: #999; color: white; margin-left: 10px; text-decoration: none; display: inline-block; }
      </style>
    </head>
    <body>
      <div class="container">
        <h1>Create New Person</h1>
        <form action="/person" method="POST">
          <div class="form-group">
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>
          </div>
          <div class="form-group">
            <label for="age">Age:</label>
            <input type="number" id="age" name="age" required min="1">
          </div>
          <div class="form-group">
            <label for="gender">Gender:</label>
            <select id="gender" name="gender" required>
              <option value="">Select Gender</option>
              <option value="Male">Male</option>
              <option value="Female">Female</option>
              <option value="Other">Other</option>
            </select>
          </div>
          <div class="form-group">
            <label for="mobile">Mobile Number:</label>
            <input type="tel" id="mobile" name="mobile" required>
          </div>
          <button type="submit" class="btn btn-submit">Create Person</button>
          <a href="/person" class="btn btn-cancel">Cancel</a>
        </form>
      </div>
    </body>
    </html>
  `);
});

// POST /person - Create a new person
app.post('/person', async (req, res) => {
  try {
    const person = new Person({
      name: req.body.name,
      age: req.body.age,
      gender: req.body.gender,
      mobile: req.body.mobile
    });
    await person.save();
    res.redirect('/person');
  } catch (err) {
    res.status(400).send('Error creating person: ' + err.message);
  }
});

// GET /person/edit/:id - Display form to edit person
app.get('/person/edit/:id', async (req, res) => {
  try {
    const person = await Person.findById(req.params.id);
    if (!person) {
      return res.status(404).send('Person not found');
    }
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Edit Person</title>
        <style>
          body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
          .container { max-width: 500px; margin: 0 auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
          h1 { color: #333; }
          .form-group { margin-bottom: 20px; }
          label { display: block; margin-bottom: 5px; color: #555; font-weight: bold; }
          input, select { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 4px; box-sizing: border-box; }
          .btn { padding: 12px 24px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
          .btn-submit { background-color: #2196F3; color: white; }
          .btn-cancel { background-color: #999; color: white; margin-left: 10px; text-decoration: none; display: inline-block; }
        </style>
      </head>
      <body>
        <div class="container">
          <h1>Edit Person</h1>
          <form action="/person/${person._id}" method="POST">
            <input type="hidden" name="_method" value="PUT">
            <div class="form-group">
              <label for="name">Name:</label>
              <input type="text" id="name" name="name" value="${person.name}" required>
            </div>
            <div class="form-group">
              <label for="age">Age:</label>
              <input type="number" id="age" name="age" value="${person.age}" required min="1">
            </div>
            <div class="form-group">
              <label for="gender">Gender:</label>
              <select id="gender" name="gender" required>
                <option value="Male" ${person.gender === 'Male' ? 'selected' : ''}>Male</option>
                <option value="Female" ${person.gender === 'Female' ? 'selected' : ''}>Female</option>
                <option value="Other" ${person.gender === 'Other' ? 'selected' : ''}>Other</option>
              </select>
            </div>
            <div class="form-group">
              <label for="mobile">Mobile Number:</label>
              <input type="tel" id="mobile" name="mobile" value="${person.mobile}" required>
            </div>
            <button type="submit" class="btn btn-submit">Update Person</button>
            <a href="/person" class="btn btn-cancel">Cancel</a>
          </form>
        </div>
      </body>
      </html>
    `);
  } catch (err) {
    res.status(500).send('Error retrieving person: ' + err.message);
  }
});

// POST /person/:id - Update person (handling PUT via POST)
app.post('/person/:id', async (req, res) => {
  try {
    await Person.findByIdAndUpdate(req.params.id, {
      name: req.body.name,
      age: req.body.age,
      gender: req.body.gender,
      mobile: req.body.mobile
    });
    res.redirect('/person');
  } catch (err) {
    res.status(400).send('Error updating person: ' + err.message);
  }
});

// PUT /person/:id - Update person (REST API)
app.put('/person/:id', async (req, res) => {
  try {
    const person = await Person.findByIdAndUpdate(req.params.id, req.body, { new: true });
    res.json(person);
  } catch (err) {
    res.status(400).send('Error updating person: ' + err.message);
  }
});

// GET /person/delete/:id - Display confirmation page
app.get('/person/delete/:id', async (req, res) => {
  try {
    const person = await Person.findById(req.params.id);
    if (!person) {
      return res.status(404).send('Person not found');
    }
    res.send(`
      <!DOCTYPE html>
      <html>
      <head>
        <title>Delete Person</title>
        <style>
          body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
          .container { max-width: 500px; margin: 0 auto; background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
          h1 { color: #d32f2f; }
          .person-info { background: #f9f9f9; padding: 15px; border-radius: 4px; margin: 20px 0; }
          .person-info p { margin: 10px 0; }
          .btn { padding: 12px 24px; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; text-decoration: none; display: inline-block; }
          .btn-delete { background-color: #f44336; color: white; }
          .btn-cancel { background-color: #999; color: white; margin-left: 10px; }
        </style>
      </head>
      <body>
        <div class="container">
          <h1>Delete Person</h1>
          <p>Are you sure you want to delete this person?</p>
          <div class="person-info">
            <p><strong>Name:</strong> ${person.name}</p>
            <p><strong>Age:</strong> ${person.age}</p>
            <p><strong>Gender:</strong> ${person.gender}</p>
            <p><strong>Mobile:</strong> ${person.mobile}</p>
          </div>
          <form action="/person/${person._id}/delete" method="POST" style="display: inline;">
            <button type="submit" class="btn btn-delete">Confirm Delete</button>
          </form>
          <a href="/person" class="btn btn-cancel">Cancel</a>
        </div>
      </body>
      </html>
    `);
  } catch (err) {
    res.status(500).send('Error retrieving person: ' + err.message);
  }
});

// POST /person/:id/delete - Delete person
app.post('/person/:id/delete', async (req, res) => {
  try {
    await Person.findByIdAndDelete(req.params.id);
    res.redirect('/person');
  } catch (err) {
    res.status(400).send('Error deleting person: ' + err.message);
  }
});

// DELETE /person/:id - Delete person (REST API)
app.delete('/person/:id', async (req, res) => {
  try {
    await Person.findByIdAndDelete(req.params.id);
    res.json({ message: 'Person deleted successfully' });
  } catch (err) {
    res.status(400).send('Error deleting person: ' + err.message);
  }
});

// Start server
app.listen(PORT, () => {
  console.log(`Server is running on http://localhost:${PORT}`);
  console.log(`View people list at http://localhost:${PORT}/person`);
});
