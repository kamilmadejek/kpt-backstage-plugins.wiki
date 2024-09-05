### Editor dialog is small and not practical

Editor is placed in a dialog which does not use available space effectively.

![image](https://github.com/user-attachments/assets/3e594786-d492-405e-a105-dfaf0bdeb60b)

**Solution proposal:**
- Redesign needed.

----

### Accordion-based design limits visibility on other sections

Example: When **Annotations** are expanded one cannot see **Labels** contents.

![image](https://github.com/user-attachments/assets/64f4c8c3-96e2-4dba-bac0-3d36fcedc574)

**Solution proposal:**
- Redesign needed.

----

### Accordion-based design shrinks available space with every nesting

![image](https://github.com/user-attachments/assets/90004523-02bd-4a32-94f0-ace28b7b8ef2)

**Solution proposal:**
- Redesign needed.

----

### Small changes in GUI editor cause multiple changes in code and comments

Example: Change of **Replicas** value from `1` to `2` causes multiple changes in the resource file. These changes are not made clear to the user until they save their changes.

![image](https://github.com/user-attachments/assets/ffba99bd-c014-4e04-89d8-f5a0b70fc182)

**Solution proposal:**
- Improve serialization process to eliminate/limit collateral changes.
- Present a preview of changes before user saves them (design needed).

----

### Application error appears and changes are lost when error is made while editing resource in YAML format

![image](https://github.com/user-attachments/assets/746ae6bb-4831-45cb-8702-3541ed097876)

**Solution proposal**
- Handle parsing errors gracefully - inform user about error, present error details, let user decide about discarding changes.

----

### Comments are trimmed-out from YAML editor for resources with GUI editor

Example: (1) Namespace resource viewer, (2) Namespace editor in the YAML mode for the same resource

![image](https://github.com/user-attachments/assets/7ce5f4f8-0dee-40cf-b99f-a2049a138486)
![image](https://github.com/user-attachments/assets/148f5f86-b11e-44aa-a864-3a0d61daf90f)

**Solution proposal**
- Preserve resources' comment nodes in GUI editors.

----

### No support for editing code-like multi-line values

Some of the resources include properties which contain code or code-like multi-line snippets. Currently GUI editors have no support for editing of this kind of content.

**Solution proposal**
- Add widget for code editing based on already used code editor.