# Project Structure

## OBJECTIVES

 1. Reduce penalty of reorganization
 

 2. Allow modules to remain independent
 

 3. Predictable filenames should make files/components easy to locate/navigate
 

 4. Unique filenames that are clear in editor tabs and easy to search
 

 5. Easy to maintain and predict


## RULES
 
* All filenames are done in spine-case - this avoids any os capitalization issues


* All Module folders are singular


* Module/component names should not end in specific verbs

  * EG user-create should be user-creator, or user-create-form


* A Verb that refers to a section name may be permissible.
  
  * IE, Chat is an acceptable module name if it is referring to the “chat”
   

* Each component gets its own folder, with a single name. Style documents (eg scss), tests, redux files, etc, and any other supporting js files may also be in this folder

  * EG: A user list component goes in the user/list folder
 
  * EG A username editor component mite go in the user/name-editor folder


*  Component files have the full directory structure, abbreviated by taking the first letter of each folder name, followed by its consonants

   * EG A user list component would be user/list/usr-lst.js

   * EG A Project Task Group List would be project/task-group/list/prjct-tsk-grp-lst.js


* All files have a .js file extension (React team recommendation)
 

## Pages

The pages folder goes outside the modules folder, and contains container/composition files.  The basic premise of pages is that, somewhere within the app, compositions are going to involve multiple modules.  In many apps, this is a source of tight coupling between what could otherwise be loose modules.  The intent of the pages folder is to designate a place that does not carry a pretence of reusability 

 
* Pages serve as an interface between components, and app routes.  There are two purposes behind pages:
   
  * To make it easy to navigate from a route to a component from a dev standpoint

  * To provide a neutral place for app-wide compositions, reducing unnecessary interdependence between various components/modules


* Actual page files should not have deep composition.  It is not a catch all - it is a place to bring together components from multiple modules which would otherwise have no reason to be related


* Pages should be refactored - like any part of an app, pages should not contain redundant code.  If a particular composition pattern shows up across multiple pages, this is a code smell, and indicates that that particular composition should be moved into a module/its own component


* Pages may contain state, especially as a layer of abstraction between the routing interface (react router paths, matches, and query variables) and components

