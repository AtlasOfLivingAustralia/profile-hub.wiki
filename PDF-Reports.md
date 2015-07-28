eFlora Reports
====

## General Info
This piece of documentation provides some information and guidelines around how the eFlora report has been implemented and what libraries and tools have been used in the development process.

The first prototype of the report tried to use the [Wkhtmltopdf Grails plugin](https://grails.org/plugin/wkhtmltopdf) but there were memory issues when generating really big documents (some pdfs can contain thousands of pages). The use case of adding a TOC, a cover page as well as adding page indexes in the footer were also very difficult to implement using this mechanism.

After that, we decided to give a go to the good old JasperReports library that has been battle tested for quite a few years already, although in principle, not as easy to use as the previous approach.

## Requirements
- Jaspersoft Studio 6.1.0: http://community.jaspersoft.com/project/jaspersoft-studio/releases
- Groovy 2.3.x+: use GVM to install (2.3.10 was used during development). Eg:
```
gvm install groovy 2.3.10
```

## Reporting engine and tooling
As we already mentioned, the chosen reporting engine is called [JasperReports](http://community.jaspersoft.com/project/jasperreports-library). More specifically we are using the latest version to date which is 6.1.0. Since version 6 also hapens that a new [`Report Book`](http://community.jaspersoft.com/documentation/tibco-jaspersoft-studio-user-guide/v610/report-books) feature has been added which covers our requirements of having a TOC, a cover page and a colophon page. To start with JasperReports is essential to read following guide:
* JasperReports Ultimate Guide: [PDF](https://github.com/AtlasOfLivingAustralia/profile-hub/raw/master/doco/jasperreports-ultimate-guide-3v2.pdf)
* A good compilation of reference information and doco can be found in [this link](http://jasperreports.sourceforge.net/sample.reference.html).

Jaspersoft Studio is a custom distribution of the Eclipse IDE with a plugin specifically designed to work with JasperReports. Familiarity with the Eclipse IDE would be beneficial, but the following guide is must read, regardless of your proficiency with the Eclipse IDE:
* Jaspersoft Studio 6.1.0 guide: [PDF](https://github.com/AtlasOfLivingAustralia/profile-hub/raw/master/doco/jaspersoft-studio-user-guide_6.1.pdf) | [HTML](http://community.jaspersoft.com/documentation/tibco-jaspersoft-studio-user-guide/v610/getting-started-jaspersoft-studio)
