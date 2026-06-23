# Challenges Faced

During the implementation of this project, I encountered several challenges:

1. Understanding Azure resource hierarchy, including Resource Groups, Storage Accounts, and Blob Containers.
2. Configuring Azure Data Factory and establishing connectivity with Azure Blob Storage through Linked Services.
3. Creating and configuring source and destination datasets correctly.
4. Understanding the purpose and usage of the Get Metadata activity for validating file properties.
5. Managing permissions using Azure IAM roles to ensure Azure Data Factory could access Blob Storage resources.
6. Troubleshooting pipeline validation and configuration issues during initial setup.

# Solutions Implemented

* Explored Azure Portal and Azure Data Factory interface (Author, Monitor, and Manage modules).
* Configured Linked Services and datasets carefully to establish secure connectivity.
* Used Get Metadata activity to validate source file properties before data transfer.
* Assigned appropriate IAM roles (Reader, Contributor, and Storage Blob Data Contributor) to enable secure resource access.
* Tested the pipeline using Debug mode and verified successful execution through the Monitor section.

# Key Learnings

Through this assignment, I learned:

* Fundamentals of Microsoft Azure cloud services.
* Resource management using Resource Groups.
* Azure Storage Account and Blob Container operations.
* Azure Data Factory architecture and pipeline development.
* Linked Services and Dataset configuration.
* Metadata validation using Get Metadata activity.
* Data movement using Copy Data activity.
* Role-Based Access Control (RBAC) and IAM permissions in Azure.
* Monitoring and troubleshooting Azure Data Factory pipelines.

# Conclusion

This project provided hands-on experience with Azure cloud services and data integration workflows. A complete end-to-end pipeline was successfully developed to validate and transfer data from a source Blob container to a destination Blob container using Azure Data Factory.
