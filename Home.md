Customizable PTA features:

- Custom Macros
  - Chat macros inserts the command into PoE chat. For example, set a macro to the PoE command `/hideout` to quickly go to your hideout using the macro.
  - [Macro Variables](https://github.com/r52/PTA/wiki/Macro-Variables) are supported for defining macros that invites or sends a trade request to the most recent whisperer.
  - URL macros open up the URL in your browser.
- Advanced Search dialog stylesheet
  - The advanced search dialog supports custom styling using stylesheets.
  - Edit `stylesheets/statdialog.qss` to customize the looks of the dialog.
  - Refer to the [Qt Style Sheets guide](https://doc.qt.io/qt-5/stylesheet.html) for references and examples.
- Price dialog template
  - The price dialog template is entirely in HTML and can be customized freely
  - A default template is provided in `templates/price/index.html`, and a different template file can be set in the settings.