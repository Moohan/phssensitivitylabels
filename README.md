# phssensitivitylabels

Apply or read Public Health Scotland sensitivity labels in Excel workbooks from R. The package writes the label metadata using [openxlsx2](https://github.com/JanMarvin/openxlsx2). It does not encrypt files or set access permissions.

## Installation

Install the development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("Moohan/phssensitivitylabels")
```

## Example

`apply_sensitivity_label()` saves back to the file you give it. This example uses a temporary workbook so it does not change an existing file.

```r
library(phssensitivitylabels)

path <- tempfile(fileext = ".xlsx")
wb <- openxlsx2::wb_workbook()
wb <- openxlsx2::wb_add_worksheet(wb, "Sheet1")
openxlsx2::wb_save(wb, path)

apply_sensitivity_label(path, "OFFICIAL")
read_sensitivity_label(path)
unlink(path)
```

The available labels are `Personal`, `OFFICIAL`, and `OFFICIAL_SENSITIVE_VMO` (visual markings only). The reader returns `"no label"` when the workbook has none and errors on an unrecognised label.

See the [MIT licence](LICENSE.md).
