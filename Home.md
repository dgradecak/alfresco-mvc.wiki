since Alfresco MVC 6.0.0
---
- Alfresco 6 is supported alongside with Spring 5.x MVC features
- New annotation @Enabled configuration for Alfresco @MVC Rest
- QueryTemplate was droped in order to reuse the new public apis and their services
- Alfresco @MVC dist (amp distribution) is dropped, since we only provide libraries instead of concrete Alfresco modules. However our samples could still be provided as AMPs too.

since Alfresco MVC 5.0.0
---
- a new project structure is created
- no alfresco modules are registered when the jar/amp files are deployed
- include samples
- include a deployable alfresco project (alfresco-mvc-samples-bom/alfresco-5.2.e). You need to configure the database and alf_data
- an AMP artifact can be build from the source code (mvn clean package). You will find it under alfresco-mvc-dist/target. However, it is better to include the dependencies in your build

