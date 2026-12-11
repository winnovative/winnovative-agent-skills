---
name: winnovative-pdf-next-pdf-forms
description: "Handle interactive PDF forms with Winnovative PDF Next: turn HTML form controls into PDF fields through PdfFormOptions (naming of fields, fonts, mapping of required and read-only, reset and submit actions, controls to exclude), build text, check box, radio button, combo box, list box and push button fields in code, and use PdfEditor.Form on existing PDFs to read and fill fields, import FDF or XFDF, export, flatten, rename and remove them."
---

# Winnovative PDF Next: turning HTML forms into PDF forms

Set the `PdfDocumentOptions.GeneratePdfFormFields` property to true and Winnovative HTML to PDF Converter turns HTML form controls into interactive PDF form fields automatically. The `HtmlToPdfConverter.PdfDocumentOptions` property returns the `PdfDocumentOptions` object

The types are in the `Winnovative.Pdf.Next` namespace. Pick the single NuGet package that matches the target platform,
such as `Winnovative.Pdf.Next.Windows`, `Winnovative.Pdf.Next.Linux` or `Winnovative.Pdf.Next.MacOS`, and install it.

## Types in this skill

- **`PdfFormOptions`**: Holds the options that apply when HTML form controls are converted to interactive PDF form fields. They govern how fields are named, how button actions are generated, su...
- **`PdfFieldNamingMode`**: Sets the way the names of PDF fields are derived from the HTML form controls
- **`PdfSubmitBehavior`**: Sets the way submit actions are produced for PDF buttons
- **`PdfSubmitFormat`**: The format in which a PDF form is submitted
- **`PdfValidationBehavior`**: Sets the mapping from HTML validation metadata to the behavior of the PDF form
- **`PdfForm`**: Represents the interactive form in a document that was loaded. Use it to read the document fields, give them values, alter how they look and to flatten them, remove them...
- **`PdfFormField`**: Base class for interactive form fields that code creates, namely text fields, check boxes, radio button groups, combo boxes, list boxes and push butto...
- **`PdfWidgetFormField`**: Base class for form fields shown in a single rectangle of a page. Its position is expressed in points and measured from the top left corner of the content area o...
- **`PdfTextField`**: An interactive form text field in which the user enters one line of text or several
- **`PdfCheckBoxField`**: An interactive form check box
- **`PdfCheckBoxStyle`**: The symbol shown when a check box or radio button is selected
- **`PdfRadioGroupField`**: An interactive form group of radio buttons in which the user picks a single button. Add the buttons with AddButton; they can be placed on dif...
- **`PdfRadioButton`**: One radio button in a radio button group, shown in a single rectangle of a page. Its position is expressed in points and measured from the top left corner of the content ...
- **`PdfChoiceFormField`**: Base class for combo boxes and list boxes, the form fields in which the user picks from a list of options
- **`PdfComboBoxField`**: An interactive form combo box, which is a drop-down list where the user picks a single option
- **`PdfListBoxField`**: An interactive form list box, which is a scrollable list where the user picks one option or more
- **`PdfChoiceOption`**: One option in a list box or combo box
- **`PdfPushButtonField`**: An interactive form push button; clicking it performs an action
- **`PdfPushButtonLayout`**: How the icon and the caption of a push button are arranged
- **`PdfFormFieldType`**: The type a form field has
- **`PdfFormFieldBorderStyle`**: The style of a form field border
- **`PdfFormFieldVisibility`**: Whether a form field is visible on screen and in print
- **`PdfFormFieldInfo`**: Describes a form field that was read from an existing document, with its type, its current value, its options and its placements in the pages
- **`PdfFormFieldWidgetInfo`**: Where a form field is placed in a page. When a field has several placements, as a radio button group does, each button has its own placement
- **`PdfFormFieldActions`**: The actions that the PDF viewer performs when the events of a form field occur. Every property keeps the action for a single event, or null when nothing is ...
- **`PdfFieldAction`**: An action that the PDF viewer carries out on a form field event, for example when a push button is clicked. This class has static methods that create the av...
- **`PdfSubmitFormAction`**: An action for sending the values of the form fields to a URL
- **`PdfResetFormAction`**: An action for returning form fields to their default values
- **`PdfHideFieldsAction`**: An action for showing or hiding form fields
- **`PdfImportDataAction`**: An action for importing the values of form fields from a FDF file
- **`PdfOpenUrlAction`**: An action for opening a URL in the web browser
- **`PdfJavaScriptAction`**: An action for running JavaScript code inside the PDF viewer
- **`PdfNamedAction`**: An action predefined by the PDF viewer, for example opening the print dialog or going to the next page
- **`PdfGoToPageAction`**: An action for displaying a document page
- **`PdfGoToNamedDestinationAction`**: An action for displaying a named destination in the document

This skill covers 35 types with 228 public members. `references/api.md` holds the full list of members
together with their shipped summaries. Never guess a member name that is missing from that list.

PDF forms can be handled in three ways:

| What to do | API to use |
|---|---|
| Turn the controls found in an HTML form into PDF fields | `HtmlToPdfConverter.PdfDocumentOptions.PdfFormOptions` (controls matched by `ExcludedFieldsSelector` stay static) |
| Add fields from code to a document that is new or that already exists | `PdfDocument.AddFormField` or `PdfEditor.AddFormField`, given a `PdfTextField`, `PdfCheckBoxField`, `PdfRadioGroupField`, `PdfComboBoxField`, `PdfListBoxField`, `PdfPushButtonField` |
| In an existing document, read the fields, fill, import or export them, and flatten, rename or remove them | `PdfEditor.Form`, which is a `PdfForm` |

Within one document every field name is unique. Push button actions and field events (`PdfFormFieldActions`) are built from the
`PdfFieldAction` types. These types cover submit, reset, hiding fields, importing data, opening a URL, going to a page or to a
named destination, JavaScript and the named actions of the viewer. Document scripts are added with `PdfDocument.AddJavaScript`
and `PdfEditor.AddJavaScript`, and the actions can call the functions these scripts define. Setting `PdfEditor.Flatten = true`
converts the fields to static content of the page.

## Converting HTML Forms into PDF Forms

The 2 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-forms-from-html-forms.htm

- PDF forms made out of HTML forms: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-forms-from-html-forms.htm

## Building PDF Forms in Code

Code can create the fields of an interactive PDF form. Call `PdfDocument.AddFormField(PdfFormField)` for a document that is being built with `PdfDocument`, or `PdfEditor.AddFormField(PdfFormField)` for an existing document loaded in `PdfEditor`. Each field has a name, a position, a size and an appearance. A field can be marked required or read-only, and scripts and actions that the PDF viewer executes can be attached to it. This topic deals only with fields created from code. The HTML to PDF converter converts the fields of a HTML form automatically, and that conversion is described in the topic.

### Types of Fields

```csharp
// A text field with a maximum length displayed in separate cells
PdfTextField accessCodeField = new PdfTextField("accessCode", 1, 130, 110, 120, 22)
{
    Font = fieldFont,
    BorderColor = PdfColor.Gray,
    MaxLength = 6,
    Comb = true,
    Description = "Six character access code"
};
pdfDocument.AddFormField(accessCodeField);

// A combo box with a selected option
PdfComboBoxField countryField = new PdfComboBoxField("country", 1, 130, 144, 180, 22) { Font = fieldFont };
countryField.AddOption("Austria", "AT");
countryField.AddOption("Romania", "RO");
countryField.SelectedValue = "RO";
pdfDocument.AddFormField(countryField);

// A group of radio buttons; each button is placed in a page
PdfRadioGroupField ticketField = new PdfRadioGroupField("ticketType") { SelectedValue = "standard" };
ticketField.AddButton("standard", 1, 130, 181, 14, 14);
ticketField.AddButton("premium", 1, 230, 181, 14, 14);
pdfDocument.AddFormField(ticketField);
```

### Actions and Scripts

```csharp
// The total is computed by the viewer from the other fields
totalField.Actions.Calculate = new PdfJavaScriptAction(
    "var prices = { standard: 350, premium: 500, student: 120 };" +
    "event.value = prices[this.getField('ticketType').value] || 0;");

// The buttons submit the form as FDF, reset it and print the document
submitButton.Action = new PdfSubmitFormAction("https://www.example.com/register") { Format = PdfSubmitFormat.Fdf };
resetButton.Action = new PdfResetFormAction(null);
printButton.Action = new PdfNamedAction(PdfNamedActionType.Print);

// The document level script defines a function used by the validate script of the email field
pdfDocument.AddJavaScript("function isValidEmail(value) { return value.length == 0 || value.indexOf('@') > 0; }");
emailField.Actions.Validate = new PdfJavaScriptAction(
    "if (!isValidEmail(event.value)) { app.alert('The email address is not valid'); event.rc = false; }");
```

The 3 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/create-pdf-forms-from-code.htm

## Filling, Flattening and Editing PDF Forms

For a loaded document, `PdfEditor` returns the interactive form as a `PdfForm` object through its `PdfEditor.Form` property. With this object you can read the document fields, set their values, import values from a FDF or XFDF file, alter how the fields look, make fields read-only or hidden, rename or remove fields, and flatten fields into static content. Exporting the current values as FDF is possible too. Nothing is written until `PdfEditor.Save` saves the document. To find out whether the loaded document contains a form, check `PdfEditor.ContainsForm`.

### Reading the Fields

```csharp
foreach (PdfFormFieldInfo field in pdfEditor.Form.Fields)
{
    string value = field.Type == PdfFormFieldType.ListBox && field.Values.Count > 0
        ? string.Join(", ", field.Values) : field.Value;
    Console.WriteLine("{0} ({1}): {2}", field.Name, field.Type, value);
}
```

### Filling the Fields

```csharp
PdfForm form = pdfEditor.Form;

form.SetValue("fullName", "John Smith");
form.SetValue("country", "DE");
form.SetValue("ticketType", "premium");
form.SetChecked("newsletter", true);
form.SetValues("sessions", new[] { "Keynote", "Panel discussion" });

// The values of a FDF file fill the fields with the same names
form.ImportData(fdfData);
```

### Flattening the Fields

```csharp
// Only the fields with a value become static content; the other fields stay editable
foreach (string fieldName in form.FieldNames)
{
    string value = form.GetValue(fieldName);
    if (!string.IsNullOrEmpty(value) && value != "Off")
        form.FlattenField(fieldName);
}
```

The 4 samples for this topic are complete in `references/examples.md`.

Topic page: https://www.winnovative-software.com/help/winnovative-pdf-next-dotnet/html/fill-flatten-and-edit-pdf-forms.htm

## Rules for all the samples in this skill

- A converter instance can be used only once. Each conversion needs its own new converter, because
  calling the same instance a second time throws an exception.
- Assign the static field `Licensing.LicenseKey` a single time in each process, and do it before the first conversion.
- For each conversion method there is also an asynchronous version. Its name ends in `Async` and it accepts a `CancellationToken`.

## Code you can run

The samples shown above are available in a form that compiles at https://github.com/winnovative/winnovative-next-samples/tree/main/docs-samples
