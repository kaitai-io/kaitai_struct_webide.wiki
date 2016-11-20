# Field selection

If you select an object or field in the tree view then the underlying bytes will be selected in the hex view and vica versa:

[[https://github.com/koczkatamas/kaitai_struct_webide/blob/master/docs/feature_field_selection.gif|alt=Screencast of field selection feature]]

# Save bytes from hex view

By right-clicking in hex view and selecting "Download" in the popup menu you can save the selected bytes as a binary file:

[[https://github.com/koczkatamas/kaitai_struct_webide/blob/master/docs/feature_hexviewer_save.gif|alt=Screencast hex view byte save feature]]

You can also drag and drop back this partial file to further inspection.

# Drag & drop files directly into editor

[[https://github.com/koczkatamas/kaitai_struct_webide/blob/master/docs/feature_drag_and_drop.gif|alt=Drag & drop feature]]

# Generate file parser for your favorite language

By right-clicking on any .ksy file in the file browser you can generate parser code for various languages: C++ (STL), C#, Graphviz, Java, Javascript, Perl, PHP, Python, Ruby.

[[https://github.com/koczkatamas/kaitai_struct_webide/blob/master/docs/feature_generate_parser.gif|alt=Generate parser feature]]

# Debugging

By adding `debugger;` into the generated code in the `JS code (debug)` tab and pressing `Ctrl+Enter`, you can break the parsing process at various points and make further inspections, access parsing state variables, etc:

[[https://github.com/koczkatamas/kaitai_struct_webide/blob/master/docs/feature_debugging.gif|alt=Debugging feature]]

