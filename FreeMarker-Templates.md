This page explains how GLUE integrates FreeMarker templates for assembling text strings in various modules. FreeMarker is a powerful templating engine that allows dynamic generation of content by combining a template with a data model.

* * * * *

**Overview of FreeMarker in GLUE**
----------------------------------

FreeMarker templates are used in GLUE modules to dynamically generate text strings based on a model, which often consists of GLUE data objects. This approach enables:

-   **Flexibility**: Customize text output based on complex data structures.
-   **Integration**: Directly access GLUE's relational database through property paths.
-   **Reusability**: Define templates that can be reused across different workflows.

Examples of modules that support FreeMarker templates include:

-   **fastaAlignmentExporter**: Customizes the FASTA header lines.
-   **webExporter**: Generates custom HTML or JSON output.

Templates are embedded within GLUE module configuration files, typically using XML syntax.

* * * * *

**Using FreeMarker Templates in GLUE**
--------------------------------------

### **Template Syntax**

FreeMarker templates use `${}` for placeholders that reference data within the model. For example, `${sequence.sequenceID}` would insert the value of the `sequenceID` property for a sequence.

### **Template in Module Configuration**

FreeMarker templates are often embedded directly into the XML configuration files of GLUE modules. For example, the `fastaAlignmentExporter` module might use the following configuration: