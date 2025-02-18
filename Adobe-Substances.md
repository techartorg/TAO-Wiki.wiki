# Designer snippets
## Update default_configuration.sbscfg projectfiles
A lot of the time we will need to add our own project files into designer - this can be run at the startup of designer to inject our own .sbsprj file path into the default so users don't have to. 

```
from xml.etree import ElementTree as ET


def update_project_files(xml_path:str, expected_path:str):
    tree = ET.parse(xml_path)
    root = tree.getroot()
    projectfiles = root.find(".//projects/projectfiles")

    if projectfiles is None:
        # Create projectfiles if it doesn't exist - this shouldn't happen unless something went very very wrong
        projects = root.find(".//projects")
        if projects is None:
            projects = ET.SubElement(root, "projects")
        projectfiles = ET.SubElement(projects, "projectfiles")
        size_elem = ET.SubElement(projectfiles, "size")
        size_elem.text = "1"
    else:
        size_elem = projectfiles.find("size")
        if size_elem is None or not size_elem.text.isdigit():
            return

        size = int(size_elem.text)
        elements = [e for e in projectfiles if e.tag.startswith("_")]

        # Check if expected_path already exists
        for elem in elements:
            path_elem = elem.find("path")
            if path_elem is not None and path_elem.text == expected_path:
                return

    # if we haven't found our path, add it
    size += 1
    size_elem.text = str(size)

    # Create new element
    new_element = ET.SubElement(projectfiles, f"_{size}")
    new_element.set("prefix", "_")
    path_elem = ET.SubElement(new_element, "path")
    path_elem.text = expected_path

    # Save changes
    tree.write(xml_path, encoding="UTF-8", xml_declaration=True)
```
