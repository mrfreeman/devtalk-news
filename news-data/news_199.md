Leonid Bugaev published jsonparser 1.8.0 on GitHub on December 27. According to the project's release notes, wildcard reads and writes now continue through an array when one element is missing the field in the path. Later elements can still match. The library extracts and updates individual fields in JSON payloads.

Consider a batch of shipment events where the first entry only reports dispatch and a later entry includes a delivery timestamp. A wildcard lookup for delivery timestamps can now reach that later entry. For a service that uses a wildcard update to normalize those timestamps, a regression fixture with the missing field at the front can check both that the later timestamp changes and that the first entry stays intact.

The release keeps existing function signatures and array callback offsets. It changes how signed index selectors are interpreted. A selector with an explicit plus or minus sign inside the brackets no longer selects an array element, although it can still match a literal object key. If your application builds paths from configuration or user input, include those generated selectors in upgrade tests alongside the usual fixtures.

https://github.com/buger/jsonparser/releases/tag/v1.8.0
