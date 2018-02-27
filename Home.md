# Table of Contents

**[Introduction](#introduction)**

**[Forms](#forms)**

# Introduction
The purpose of this document is to provide coding examples of the spectrum of HTML5 components that can be used in conjunction with the accessibility team to create a library of components that have passed the accessibility criteria as defined by [WCAG 2.0 and the AT testing tool documentation](https://atos365-my.sharepoint.com/:f:/r/personal/oliver_barnes_atos_net/Documents/Accessibility%20Leeds%20Team%20Testing%20Reports/Templates?csf=1&e=uzdWbb).

The functionality of all coding samples been subjected to testing on the following browsers with JAWS 2018.

Google Chrome [Version 63.0.3239.132 (Official Build) (64-bit)]
Internet Explorer 11 [Version 11.0.9600.18920] 

# Forms

## Validation techniques

The following code sample illustrates how in-line form validation is implemented in Angular 2 / 4.

```html
   <fieldset class="form-group">
      <label for="firstName">First Name</label>
      <input type="text" class="form-control" id="firstName" minlength="3" maxlength="30" placeholder="Please enter the first name"
        name="firstName" [(ngModel)]="record.firstName" #firstName="ngModel" required>
      <div *ngIf="firstName.errors && (firstName.dirty || firstName.touched)" class="alert alert-danger">
        <div [hidden]="!firstName.errors.required" role="alert">The contact first name is required!</div>
        <div [hidden]="!firstName.errors.minlength" role="alert">The contact first name must be at least 3 characters long.</div>
        <div [hidden]="!firstName.errors.maxlength" role="alert">The contact first name cannot be more than 30 characters long.</div>
      </div>
    </fieldset>
```

This in-line implementation of form validation favours the user experience of a sighted user since there is an instant visual alert to the screen, informing the user that the input field in focus is invalid.
As a sighted user, they can react to the message instantaneously and correct accordingly.

Although a comparable solution can be implemented for screen readers using the ARIA semantic framework, there are functional discrepancies in performance between IE and Chrome, with Chrome being the more accurate performer.
Testing the above code extract using Chrome with JAWS 2018, the alert messages are audio-translated in the same manner as they are alerted to the screen.
However, testing the same code extract in IE yielded an unsatisfactory experience as the alert messages failed to be audio-translated and as such the user reliant upon a screen-reader would not be able to complete the form.  

Taking this usability account into consideration, the alternative implementation would be to generate the error messages at the bottom of the form just before the submit button.

A code extract is as follows:-

```html
      <div *ngIf="firstName.errors && (firstName.dirty || firstName.touched)">
        <div [hidden]="!firstName.errors.required" role="alert">
          <a (click)="getFocus('firstName')">The contact first name is required!</a>
        </div>
        <div [hidden]="!firstName.errors.minlength" role="alert">
          <a (click)="getFocus('firstName')">The contact first name must be at least 3 characters long.</a>
        </div>
        <div [hidden]="!firstName.errors.maxlength" role="alert">
          <a (click)="getFocus('firstName')">The contact first name cannot be more than 30 characters long.</a>
        </div>
      </div>
```

This code extract would need to be duplicated for each form element and the error handling messages changed according to purpose.
Finally, the completed routine would need to be nested inside the following tag handler and to manage the appropriate render to the screen. 

```html
     <div *ngIf="!newForm.form.pristine && !newForm.form.valid" class="alert alert-danger">
     
     		...
     </div>
```

## Multiple Choice

The following code sample illustrates a multiple choice option. The question is set within the `<legend>` tag followed by a series of radio buttons and associated labels defining the multiple choice options.

This feature has been tested in both Chrome and IE with similar results. The only difference being that the screen-reader repeats the question before each option the user selects.
IE only audio-translates the option that the user has selected

```html
    <fieldset>
       <legend>The play <cite>Hamlet</cite> was written by:</legend>
       <input type="radio" id="shakesp" name="hamlet" checked="checked" value="a">
       <label for="shakesp">William Shakespeare</label>
       <br />
       <input type="radio" id="kipling" name="hamlet" value="b">
       <label for="kipling">Rudyard Kipling</label>
       <br />
       <input type="radio" id="gbshaw" name="hamlet" value="c">
       <label for="gbshaw">George Bernard Shaw</label>
       <br />
       <input type="radio" id="hem" name="hamlet" value="d">
       <label for="hem">Ernest Hemingway</label>
       <br />
       <input type="radio" id="dickens" name="hamlet" value="e">
       <label for="dickens">Charles Dickens</label>
    </fieldset>
```

## Check Box

```html
    <fieldset>
      <legend>Please select every sport you play:</legend>
      <input type="checkbox" id="cricket" name="sports" value="cricket">
      <label for="cricket">Cricket</label>
      <br />
      <input type="checkbox" id="football" name="sports" value="football">
      <label for="football">Football</label>
      <br />
      <input type="checkbox" id="baseball" name="sports" value="baseball">
      <label for="baseball">Baseball</label>
      <br />
      <input type="checkbox" id="tennis" name="sports" checked="checked" value="tennis">
      <label for="tennis">Tennis</label>
      <br />
      <input type="checkbox" id="basketball" name="sports" value="basketball">
      <label for="basketball">Basketball</label>
    </fieldset>
```

## Combobox

```html
    <fieldset>
      <label for="bird-selector">Choose your favourite Bird:</label>
      <select size="1" id="bird-selector" aria-controls="bird-info">
        <option>Black Redstart</option>
        <option>Greenshank</option>
        <option>Meadow Pipit</option>
        <option>Sandwich Tern</option>
      </select>
    </fieldset>
```

## Combobox option group

```html
    <fieldset>
      <legend>Please select a group option:</legend>
      <label for="group-options">group option:</label>
      <select id="group-options" aria-controls="group-options">
        <optgroup label="Group 1">
          <option>Option 1.1</option>
        </optgroup>
        <optgroup label="Group 2">
          <option>Option 2.1</option>
          <option>Option 2.2</option>
        </optgroup>
        <optgroup label="Group 3" disabled>
          <option>Option 3.1</option>
          <option>Option 3.2</option>
          <option>Option 3.3</option>
        </optgroup>
      </select>
    </fieldset>
```

## Email autocomplete

```html
    <fieldset>
      <label for="email">Email</label>
      <input type="email" placeholder="email@domain.com" list="defaultEmails">

      <datalist id="defaultEmails">
        <option value="jbond007@mi6.defence.gov.uk">
          <option value="jbourne@unknown.net">
            <option value="nfury@shield.org">
              <option value="tony@starkindustries.com">
                <option value="hulk@grrrrrrrr.arg">
      </datalist>
    </fieldset>
```

## File selector

```html
    <fieldset>
      <label for="myFile">File</label>
      <input id="myFile" name="myFile" type="file">
    </fieldset>
```

## Image 

```html
    <fieldset>
      <label for="image">Image</label>
      <input id="image" type="image" alt="Login" src="https://raw.githubusercontent.com/mdn/learning-area/master/html/forms/image-type-example/login.png">
    </fieldset>
```

## Range slider

```html
    <fieldset>
      <label for="range">Range</label>
      <input id="range" type="range" max="10" min="0" step="2">
    </fieldset>
```

## Range slider

```html
  <fieldset>
     <label for="metre"> Heat the oven to:</label>
     <meter id="metre" low="250" high="450" min="200" max="500" value="350">350 degrees</meter>
  </fieldset>
```

## Progress slider

```html
  <fieldset>
     <label for="progress">Progress bar:</label>
     <progress id="progress" value="70" max="100">70%</progress>
  </fieldset>
```

## Colour picker

```html
    <fieldset>
      <label for="colour">Colour</label>
      <input id="colour" type="color" value="#ff0000">
    </fieldset>
```

## Date picker

```html
    <fieldset>
      <label for="date">Date</label>
      <input id="date" type="date">
    </fieldset>
```

## Date and Time selector

```html
    <fieldset>
      <label for="datetime">Date & Time</label>
      <input id="datetime" type="datetime-local">
    </fieldset>
```

## Month selector

```html
    <fieldset>
      <label for="month">Month</label>
      <input id="month" type="month">
    </fieldset>
```

## Week selector

```html
    <fieldset>
      <label for="week">Week: </label>
      <input type="week" id="week">
    </fieldset>
```

## Time selector

```html
    <fieldset>
      <label for="startTime">Start time: </label>
      <input type="time" id="startTime">
    </fieldset>
```

## Number selector

```html
    <fieldset>
      <label for="number">Number</label>
      <input id="number" type="number" value="42">
    </fieldset>
```

## Password input

```html
    <fieldset>
      <label for="userPassword">Password</label>
      <input id="userPassword" type="password">
    </fieldset>
```

## Numeric PIN input

```html
    <fieldset>
      <label for="pin">PIN</label>
      <input id="pin" type="password" id="pin" type="password" inputmode="numeric" minlength="4" maxlength="8" size="8">
    </fieldset>
```

## Search input

```html
    <fieldset>
      <input type="search" id="mySearch" name="q" placeholder="Search the site...">
      <button>Search</button>
    </fieldset>
```

## Telephone input

```html
    <fieldset>
      <label for="telNo">Enter a telephone number (in the form xxx-xxx-xxxx): </label>
      <input id="telNo" name="telNo" type="tel" placeholder="123-4567-8901" required pattern="[0-9]{3}-[0-9]{4}-[0-9]{4}">
    </fieldset>
```

## URL input

```html
    <fieldset>
      <label for="url">url: </label>
      <input type="url" id="url">
    </fieldset>
```

