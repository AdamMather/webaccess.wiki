# Table of Contents

**[Introduction](#introduction)**

**[Coding Examples](#coding-examples)**

# Introduction
The purpose of this document is to provide coding examples of the spectrum of HTML5 components that can be used in conjunction with the accessibility team to create a library of components that have passed the accessibility criteria as defined by [WCAG 2.0 and the AT testing tool documentation](https://atos365-my.sharepoint.com/:f:/r/personal/oliver_barnes_atos_net/Documents/Accessibility%20Leeds%20Team%20Testing%20Reports/Templates?csf=1&e=uzdWbb).

# Coding Examples

## Inline form validation

This is an extract of an angular form which scaffolds an input text element. The code has previously been tested on Google Chrome [Version 63.0.3239.132 (Official Build) (64-bit)] using JAWS 2018 Edition.

In order to fully replicate this functionality the form will need to be backed by a model. For the full project, please refer to the repository.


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
## Combo Box
```html
  <select size="1" id="bird-selector" aria-controls="bird-info">
    <option>Black Redstart</option>
    <option>Greenshank</option>
    <option>Meadow Pipit</option>
    <option>Sandwich Tern</option>
  </select>
```
## Button
