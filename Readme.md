<!-- default badges list -->
![](https://img.shields.io/endpoint?url=https://codecentral.devexpress.com/api/v1/VersionRange/128602594/24.2.1%2B)
[![](https://img.shields.io/badge/Open_in_DevExpress_Support_Center-FF7200?style=flat-square&logo=DevExpress&logoColor=white)](https://supportcenter.devexpress.com/ticket/details/T437883)
[![](https://img.shields.io/badge/📖_How_to_use_DevExpress_Examples-e9f6fc?style=flat-square)](https://docs.devexpress.com/GeneralInformation/403183)
[![](https://img.shields.io/badge/💬_Leave_Feedback-feecdd?style=flat-square)](#does-this-example-address-your-development-requirementsobjectives)
<!-- default badges end -->
# Reporting for WinForms - How to Bind a Report to a Microsoft Access Database Using SelectQuery in Code

This example creates the data source that retrieves data from an .MDB file using the SQL query created in code, and displays data in a simple report created at runtime.

> [!NOTE]
> The example uses the `Access2007ConnectionParameters` class to connect to the *nwind.mdb* file. Install the [Microsoft Access Database Engine 2016](https://www.microsoft.com/en-us/download/details.aspx?id=54920) with the same bitness as the application (x86). The engine bitness usually must also match the bitness of the Microsoft Office installation on the computer.

The [SqlDataSource](https://docs.devexpress.com/CoreLibraries/DevExpress.DataAccess.Sql.SqlDataSource) instance is created at runtime with the connection string that specifies the MDB file location. The data source needs a query to retrieve data. In this example, the query is the [SelectQuery](https://docs.devexpress.com/CoreLibraries/DevExpress.DataAccess.Sql.SelectQuery) instance. The [SelectQueryFluentBuilder](https://docs.devexpress.com/CoreLibraries/DevExpress.DataAccess.Sql.SelectQueryFluentBuilder) API allows method chaining for query creation. The query selects columns from two data tables with an inner join relation, and sorts, groups, filters, and aggregates data. The newly created query is added to the [SqlDataSource.Queries](https://docs.devexpress.com/CoreLibraries/DevExpress.DataAccess.Sql.SqlDataSource.Queries) collection. 

A report is the [XtraReport](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XtraReport) class instance that contains a [Detailband](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.DetailBand) and a [Label](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XRLabel) control. Depending on the [Data Binding mode](https://docs.devexpress.com/XtraReports/119236/detailed-guide-to-devexpress-reporting/use-expressions/data-binding-modes), the control uses the [DataBindings](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XRControl.DataBindings) or the [ExpressionBindings](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XRControl.ExpressionBindings) property to bind to data.

Use the report's [DataSource](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XtraReportBase.DataSource) and [DataMember](https://docs.devexpress.com/XtraReports/DevExpress.XtraReports.UI.XtraReportBase.DataMemeber) properties to assign the data source to the report.

## Files to Review

* [Form1.cs](CS/RuntimeBindingToMdbDatabase/Form1.cs) (VB: [Form1.vb](VB/RuntimeBindingToMdbDatabase/Form1.vb))

## Documentation

* [Bind Reports to Data](https://docs.devexpress.com/XtraReports/15034/detailed-guide-to-devexpress-reporting/bind-reports-to-data)

<!-- feedback -->
## Does This Example Address Your Development Requirements/Objectives?

[<img src="https://www.devexpress.com/support/examples/i/yes-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=reporting-winforms-bind-mdb-with-select-query&~~~was_helpful=yes) [<img src="https://www.devexpress.com/support/examples/i/no-button.svg"/>](https://www.devexpress.com/support/examples/survey.xml?utm_source=github&utm_campaign=reporting-winforms-bind-mdb-with-select-query&~~~was_helpful=no)

(you will be redirected to DevExpress.com to submit your response)
<!-- feedback end -->
