A draft overview of our Catalog Items. Eventually this information should be on our VRE documentation page. The idea is that information in the tables below links to general instructions -- for instance, "GUI" will link to general documentation for logging in to SRC workspaces via Guacamole or RDP, "Yoda (Webdav)" will link to general instructions for mounting Yoda on a workspace, etc.

# Programming and Modelling Environments

  -----------------------------------------------------------------------------------------------
  Name        Software    Login Methods Configure   GPU    Data Transfer    Operating   Support
              Available                 Custom                              System      
                                        Packages                                        
  ----------- ----------- ------------- ----------- ------ ---------------- ----------- ---------
  Python      Python,     GUI, CLI      Yes         No     ResearchDrive,   Ubuntu      UU RDM
  Workbench   Pyenv,                                       irods-cli, Yoda  Linux       
              Poetry,                                      (webdav)                     
              Miniconda                                                                 

  Python      Python,     GUI, CLI      Yes         Yes    ResearchDrive,   Ubuntu      UU RDM
  Workbench   Pyenv,                                       irods-cli, Yoda  Linux       
  CUDA        Poetry,                                      (webdav)                     
              Miniconda                                                                 

  R-Studio    R-Studio    Web           No          Yes    ResearchDrive,   Ubuntu      SURF
                          Application                      irods-cli        Linux       

  Jupyter     Python, R,  Web           Yes         Yes    ResearchDrive,   Ubuntu      SURF
  Notebook    Julia,      Application                      irods-cli        Linux       
              Jupuyter                                                                  
              Lab                                                                       

  Matlab      Matlab      GUI           No          Yes?   ResearchDrive,   Ubuntu      UU RDM
                                                           irods-cli, Yoda  Linux       
                                                           (webdav)                     

  Stata       Stata       GUI           No          Yes?   ResearchDrive,   Ubuntu      UU RDM
                                                           irods-cli, Yoda  Linux       
                                                           (webdav)                     

  Stata       Stata       GUI           No          Yes?   ResearchDrive    Windows     UU RDM
                                                                            Server 2019 
  -----------------------------------------------------------------------------------------------

# Analysis Tools and Utilities

ASReview
Grobid
WhisperX

# Data Processing and Pipelines

?