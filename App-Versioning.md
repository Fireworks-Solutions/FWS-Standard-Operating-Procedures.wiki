## Purpose
The purpose of this SOP is to provide guidelines for versioning apps using Markdown. Consistent versioning helps track changes, facilitate collaboration, and ensure proper documentation.

***

## Scope
This SOP applies to all team members involved in app development, including developers, project managers, and documentation personnel.

***

## Definitions
* ### App Version: 
  A unique identifier assigned to each release of the app, typically following a specific format (e.g., MAJOR.MINOR.PATCH).
* ### MAJOR: 
  Represents major changes or additions that may introduce compatibility issues or significant feature enhancements.
* ### MINOR: 
  Signifies minor updates, new features, or improvements that maintain backward compatibility.
* ### PATCH: 
  Denotes bug fixes, patches, or small updates without altering the functionality or introducing new features.

***

## Procedure
1. ### Versioning Format: 
   Adhere to the MAJOR.MINOR.PATCH format for versioning. Update each component according to the nature of the changes.
1. ### Initial Version: 
   Start with an initial version (e.g., 1.0.0) when launching a new app.
1. ### Git Repository: 
   Ensure the app code is version-controlled using a Git repository. Create a new branch for each major version, such as v1.0.x for the initial version.
1. ### Version File: 
   Create a dedicated file in the app's repository to track and document version changes, such as VERSION.md.
1. ### Changelog: 
   Maintain a Changelog file (e.g., CHANGELOG.md) to record a summary of changes for each version. Include details such as features added, bugs fixed, and any notable improvements.
1. ### Version Update Process:
   **MAJOR Version Update:**
      * Increment the MAJOR version when introducing significant changes or non-backward-compatible features.
      * Update the Changelog to reflect the major changes.
      * Merge the development branch into the main branch (e.g., main or master) after thorough testing and quality assurance.
      * Tag the commit with the new MAJOR version (e.g., v2.0.0).
   
   **MINOR Version Update:**
      * Increment the MINOR version when adding new features or making improvements without breaking backward compatibility.
      * Update the Changelog to document the additions and improvements.
      * Merge the development branch into the main branch after appropriate testing.
      * Tag the commit with the new MINOR version (e.g., v1.1.0).
   
   **PATCH Version Update:**
      * Increment the PATCH version for bug fixes, security patches, or minor updates.
      * Update the Changelog to reflect the bug fixes or patches.
      * Merge the development branch into the main branch after testing.
      * Tag the commit with the new PATCH version (e.g., v1.0.1).
      * Release Notes: Create release notes in Markdown format for each version, including information about significant changes, known issues, and any additional instructions.
1. ### Communication: 
   Share release notes and the Changelog with relevant stakeholders, including team members, project managers, and testers, to keep everyone informed about the changes.
1. ### Updating Documentation: 
   Update the app's documentation, user guides, and any external references affected by the version changes.

***

## Project Management Version Template
Version controlling need to be documented for all teams using the below template

[Template Link](https://docs.google.com/spreadsheets/d/1OfNwlOIbbnV8saY8i7-QLw-jLm3ndcJ4XWjRrw4s0yo/edit?usp=sharing)