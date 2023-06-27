## Cypress install
### json file creation
npm -i init

### install cypress
npm install cypress --save-dev

### open/run cypress
node_modules\.bin\cypress open
node_modules\.bin\cypress run

## Making CSS from HTML code
id = checkBox => cy.get("#checkBox")
class = "ui-menu-item" => cy.get(".ui-menu-item")
value = "radio2" => cy.get("[value='radio2']")
nth-child = "tr td":nth-child(2)

## Test case syntax
describe('My First Test', () => {
  it('Does not do much!', () => {
    expect(true).to.equal(true)
  })
})


## Import of file with constants
/// <reference types="Cypress" />
import {
  blurSetting,
  cardVisitButton,
  currencyDollar,
  homePageFramerURL,
  numberOfFAQQuestions,
  phoneType,
  submitButtonColor,
} from "../../data/constants";

## File with constants
export const homePageFramerURL = "https://mind-wend-913065.framer.app/";
export const currencyDollar = "$";
export const numberOfFAQQuestions = 4;
export const cardVisitButton = "Visit";
export const submitButtonColor = "rgb(255, 82, 79)";
export const blurSetting = "opacity: 1";
export const phoneType = "iphone-xr";

## Before each test
describe("TEST SUITE #1", () => {
  beforeEach(function () {
    //runs once before all tests in the block
    cy.visit(homePageFramerURL);
  });