To export a job to a autonomous executable job : right clic on the job => export. A zip file is generated. It contains all the needed stuff except the external resources that are not in the project.

In the generated xxx_run.sh, change the -Xms and -Xmx parameters to 128M and 256M.

Don't forget to add external resources in the zip file.

---

To map XML schemas in component (eg : tXMLMap), use an external file whicih contains the required schema with the import functionnality.



TO BE COMPLETED.