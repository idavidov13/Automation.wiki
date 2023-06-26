npm -i init

npm install cypress --save-dev

node_modules\.bin\cypress

---------------------------------
describe('My First Test', () => {
  it('Does not do much!', () => {
    expect(true).to.equal(true)
  })
})
---------------------------------

---------------------------------
/// <reference types="Cypress" />

import { homePageFramerURL, phoneType } from "../../data/constants";
---------------------------------

---------------------------------
export const homePageFramerURL = "https://mind-wend-913065.framer.app/";
export const currencyDollar = "$";
export const numberOfFAQQuestions = 4;
export const cardVisitButton = "Visit";
export const submitButtonColor = "rgb(255, 82, 79)";
export const blurSetting = "opacity: 1";
export const phoneType = "iphone-xr";
---------------------------------