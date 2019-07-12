# Summary
Examination project on the subject of "Basics of developing applications using Windows Forms", performed by me at the STEP Computer Academy. This project consists of two projects: the first is graphics based on WinForms, the second is models.

Project grade: 12/12. Lecturer: Vasilenko Igor Grigorevich.

# Architecture
One pattern used: MVP

## Why this pattern?
Because we work with the WinForms application, and for this in this project, the implementation through it is highly recommended.

## The expected principle of the program
As a work with the program, the user is provided with the main and unified view in the form of a form under the name **Dashboard (view)**. Any user actions that cause certain events, those events that are included in the business logic, we process in **DashboardPresenter (presenter)**. DashboardPresenter, in turn, interacts with its internal collection, which we initialized with false information for example. It is important that such initialization will be for only if there is no specific file in the local folder of the program, otherwise, the data will be filled with data from the file. The data in the file is recorded and stored by binary serialization and deserialization, the collection and the user collection.

## Problems
1. Incorrect storage of the property "Name" in the user model, and as a result, it is necessary to describe a separate structure.

2. ComboBox should be replaced with ListBox, and as a result, reorganize the layout.

3. Context menu items "Add" and "Save", it is better to put in separate buttons instead of poorly usable "small" context menu, and as a result, also reorganize the layout.

4. The DataManager class is best divided into two separate classes that implement a model-typed **ObservableCollection**.