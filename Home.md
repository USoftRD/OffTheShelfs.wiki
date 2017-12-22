<img src="https://www.usoft.com/static/prod/images/USoft-logo.png">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>Welcome to USoft's Off-The-Shelf Models and Components!</b>

***

## Introduction

This GITHUB contains datamodels and components which can be used in [USoft Developer 9.1](https://www.usoft.com/technology) or higher. All you need to do to use them is to import their definitions into USoft's repository.

_IMPORTANT_:

The Off the Shelf datamodels and components in this GITHUB are delivered on an "as is" basis: the impact of their use in applications, e.g. the need for managing versions and making patches, is not part of standard maintenance agreements. You are free to use and alter the models and components as you wish.

## Importing Datamodels and Components

All datamodels and components in this GITHUB are Teamwork XML exports. Teamwork object shopping can be used to import a model or component into your repository. For easy of use, there is a dialog in USoft Definer which can be used to browse this GITHUB repository and import a model or component with a single click into your USoft repository. In the definer, from the "TEAMWORK->Object Shopping" menu, select "Import Off The Shelf". A dialog will open and will start reading the information in this GITHUB repository. Select one or more rows and press the import button to add the selected definitions to your USoft repository. Each datamodel/component contains a description for what it is for, how to use it, and what needs to be done to start using it (like adding a constructor-sql, checking constraints, etc).

## Contributing

We encourage you to contribute to this GITHUB!<br>
To start contributing: fork this repository, add your models/components, and send us a pull-request. After reviewing your request we will add the models/components to this repository.

Before adding datamodels and components, please read and follow the following guidelines:
* Provide a unique name for each model/component
* Use the prefix 'OTS' (OffTheShelf) in all objects in your model (tables, domains, components) in order to avoid nameclashing as much as possible when importing into an existing repository.
* Use teamwork-export to create the export file
* Put each model/component (or groups of, if they form 1 definition together) in their own export file and put them in a separate folder. Give the folder the same name as the export file
* Accompany the export file with an XML file with the extension 'lbl' (label). In that file, give a clear description of your model/component and specify the type (JAVA Component, DataModel, etc.). You can take a look at one of the existing models/components on how the file should look like.

## Exceptions

There are three components in the repository, BIRT, JDBCTABLE and LDAP, for which the source of the component is not in this github. These components are included in the USoft product set and are automatically installed when installing USoft. In this GITHUB repository you can find the RDMI definitions for these components. For the BIRT component you can find additional documentation in the [online USoft help](https://developer.usoft.com). 

## Using the models and components in 9.0

The definition of the models and components in this GITHUB are to be used in USoft Developer version 9.1 or higher.<BR/>
However, since the definitions are in teamwork xml files, they often can be used in 9.0 as well. In 9.0, there is no dialog yet for direct communication with this GITHUB repository but you can get a teamwork XML export from this GITHUB repository, download it, and import it in a USoft 9.0 repository. Most of the definitions are compatible with 9.0 but there are some new columns and tables in 9.1. This means you will have to edit the XML export file manually before you can import it into 9.0.
