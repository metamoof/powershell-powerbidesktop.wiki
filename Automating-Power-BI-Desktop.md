I'm obviously not the only person who's attempted to automate Power BI Desktop.

I've placed some information as to what I think is happening over in [this comment on a question by @sio](https://github.com/metamoof/powershell-powerbidesktop/issues/3#issuecomment-418313579)

# Power BI Desktop Powershell Modules
* [PowerBIPS and PowerBIPS.Tools](https://github.com/DevScope/powerbi-powershell-modules) - serves as inspiration for these modules
* [Storing and using information from a dynamic data source using PBI desktop](https://community.powerbi.com/t5/Desktop/Storing-and-using-information-from-a-dynamic-data-source-using/td-p/207293/page/2) - This page has a rather fully-fledged script that also serves as inspiration. The idea is that I can recreate that script decoupled from the Power BI Desktop interactions

# Power BI Online Powershell Modules
* [Official Microsoft Power BI Cmdlets](https://github.com/Microsoft/powerbi-powershell) - supposedly only for use with the online Power BI Service, but it may be possible to use some of them for Desktop, too, or at least learn enough about how Desktop is set up

# Powerquery Stand-alone
* This project appears to be [a wrapper around the PowerQuery SDK for .NET](https://github.com/gsimardnet/PowerQueryNet)
* Microsoft have stated that they are [not going to do a standalone command](https://github.com/Microsoft/DataConnectors/issues/149)

Things to comment on:
* [ ] Is there a way to Hide tables using SSAS commands?
  - could be useful for bodging unit testing
* [ ] Is there a way to force publishing online? Maybe uploading the PBIX using the Online Powershell cmdlets?
* [ ] Is there a way to change a parameter in the Powerquery model?
* [ ] Is there a way to call a Powerquery function?
* [ ] Is there a way to change the data in the model, without having to refresh form external sources?