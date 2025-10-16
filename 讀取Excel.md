1. View (上傳表單)
HTML
<form asp-controller="Excel" asp-action="Upload" method="post" enctype="multipart/form-data">
    <input type="file" name="file" />
    <button type="submit">上傳並讀取Excel</button>
</form>
2. Controller
C#
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using OfficeOpenXml;
using System.Threading.Tasks;

public class ExcelController : Controller
{
    [HttpPost]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        if (file == null || file.Length == 0)
            return Content("請選擇一個Excel檔案");

        ExcelPackage.LicenseContext = LicenseContext.NonCommercial;

        string cellValue = string.Empty;

        using (var stream = file.OpenReadStream())
        using (var package = new ExcelPackage(stream))
        {
            var worksheet = package.Workbook.Worksheets["Sheet1"];
            if (worksheet == null)
                return Content("找不到Sheet1");

            cellValue = worksheet.Cells["B6"].Text;
        }

        return Content($"Sheet1中B6的值是: {cellValue}");
    }
}
重點
IFormFile 的檔案可以用 file.OpenReadStream() 取得 Stream。
將這個 Stream 直接丟給 EPPlus 的 ExcelPackage，就不用先存到硬碟。
讀取完後直接取得 worksheet.Cells["B6"] 內容。
記得表單要加 enctype="multipart/form-data" 才可上傳檔案。