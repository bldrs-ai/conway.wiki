# IFC Parser Quirks

Some building tools output IFC files that do not fully adhere to the spec. Below is a list of permissive flags implemented in Conway.

1. ```relAssociatesMaterialRelatedObjects``` - This flag permits invalid IFC types attached to related objects on IfcRelAssociatesMaterials.

2. ```reflectanceMethod``` - This flag permits a null reflectance method parameter for IfcReflectanceMethod, a nonnullable field on IfcSurfaceStyleRendering.