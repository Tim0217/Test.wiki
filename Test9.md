public override void OnActionExecuting(ActionExecutingContext context)
{
    // 避免在 Error 頁面重複驗證造成無限轉址
    var controllerName = context.RouteData.Values["controller"]?.ToString();
    var actionName = context.RouteData.Values["action"]?.ToString();
    var areaName = context.RouteData.Values["area"]?.ToString();

    if (controllerName == "Home" && actionName == "Error" && string.IsNullOrEmpty(areaName))
    {
        base.OnActionExecuting(context);
        return;
    }

    string adAccount = getUserAdAccount();
    if (!string.IsNullOrEmpty(adAccount))
    {
        var hrUser = hrUserManager.getByLoginIdAtWork(adAccount);
        if (!string.IsNullOrEmpty(hrUser.workId) && !string.IsNullOrEmpty(hrUser.officeMail))
        {
            ViewBag.currentUserRole = getCurrentUserRole();
        }
        else
        {
            context.Result = new RedirectToActionResult("Error", "Home", new { area = "" });
            return;
        }
    }
    else
    {
        context.Result = new RedirectToActionResult("Error", "Home", new { area = "" });
        return;
    }

    base.OnActionExecuting(context);
}