# DeliverGate Associate QA Engineer Practical Examination

## Project Overview

This repository contains the QA documentation prepared for the DeliverGate Associate QA Engineer practical examination.

The testing was performed against the provided DeliverGate demo webshop environment.

## Testing Scope

The following areas were tested:

- User registration, login and logout
- Invalid credentials and duplicate registration
- Outlet selection and navigation
- Order Now food search
- Cart addition, removal and quantity updates
- Cart subtotal, discount and total calculations
- API and client-server behaviour
- Exploratory testing and defect reporting
- Cross-browser testing
- Responsive/mobile viewport testing
- Risk-based test prioritisation

## Deliverables

### Documentation

- Functional test cases
- API and technical testing notes
- Bug report
- Cross-browser and responsive testing results
- Risk matrix
- Test Summary Report

### Evidence

The Evidence directory contains screenshots and screen recordings associated with test cases and defects.

## Tools Used

- Google Chrome
- Microsoft Edge
- Chrome Developer Tools
- Windows responsive/device mode
- Microsoft Excel
- Microsoft Word
- Windows Snipping Tool

## Key Findings

Some of the major issues identified during testing include:

1. Rapid registration submissions create multiple customer accounts.
2. Invalid login credentials return HTTP 500 Internal Server Error.
3. Cart items and totals remain available after logout.
4. Contact-number validation does not change according to the selected country code.
5. Whitespace-only food searches display an incorrect no-food-items message.

## Release Recommendation

Based on the executed testing and identified defects, the application is currently assessed as:

**Not Ready for Production Release**

High-priority authentication, registration, session-management and cart issues should be resolved and retested before release.

## Repository Structure

```text
Documentation/
    DeliverGate_QA_Documentation.xlsx
    DeliverGate_Test_Summary_Report.pdf

Evidence/
    Recordings/
