The usage of the document class is extremely straightforward:

- install the package (see [Manual Installation](Manual-Installation)) or just copy `TOPletter.cls` and `LogoPolitoBlu.pdf`
  in your current folder
- the TOPletter document class must be declared as the base for the document.
  i.e. using `\documentclass{TOPletter}` at the top of the document.
- the customization macros must be used to define the details of the letter,
  i.e. organization details, personal information, and letter subject.
- the body of the letter can be written as a regular LaTeX document.

An example of a document using the TOPletter class is [provided](Example).

## Organizational Unit
The name of the department can be specified using the `\dipartimentoDi{⟨department name⟩}` macro.
By default the organizational unit is a department, but it is possible to set the type of the organizational unit using `\struttura{⟨structure type⟩}` macro.

## Personal Info
`\nome{⟨name and surname⟩}` Defines the name of the person, it should include
both first and last names as they will appear in the header of the letter and at the
end of the letter (after the date).

`\ruolo{⟨role⟩}` defines the role of the person, e.g. Full Professor.

`\telefono{⟨phone number⟩}` defines the office phone number. 

`\email{⟨email⟩}` defines the email address of the person

The above information is mandatory and an error is reported if any is missing. \homepage \homepage{⟨url⟩} defines the (optional) URL of the personal home page.

`\fax{⟨fax ⟩}` defines the (optional) fax number.

`\firma{⟨image file⟩}` defines an image file (typically a PNG) that contains a
scanned signature of the person.

## Letter Details
`\soggetto{⟨subject⟩}` defines the subject of the letter, that will appear, at the top of the letter preceded by the word ”Subject:” (or ”Soggetto:” if the language is italian).

The above macro is the only mandatory for the letter details.

`\destinatario{⟨recipient⟩}` defines the recipient of the letter, if no recipient is provided the letter will be addressed to ”To whom it may concern” (or ”A chi di competenza” if the languaga is italian).

`\luogo{⟨place⟩}` defines the place that accompanies the date, it is by default
”Torino”

`\data{⟨date⟩}` defines a date to be used at the bottom of the letter instead of the
current date.
\esoggetto \esoggetto{⟨label⟩} changes the word that precedes the subject topic, replaces
the default "_Subject:_". 

## Logo

`\logo{⟨image file⟩}` defines the image file containing the logo used in the header of the letter. The logo must be square with at least 400x400 pixel resolution. The default is the Politecnico di Torino logo.

## Language
The document language can be specified as either italian or english as class parameter e.g. as `\documentclass[italian]{TOPletter}`. The default language is `italian`.

