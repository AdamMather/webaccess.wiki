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

## Combo Box
```html
  <label for="bird-selector">Choose your favourite Bird:</label>
  <select size="1" id="bird-selector" aria-controls="bird-info">
    <option>Black Redstart</option>
    <option>Greenshank</option>
    <option>Meadow Pipit</option>
    <option>Sandwich Tern</option>
  </select>
```
