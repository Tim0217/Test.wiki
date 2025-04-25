public override void OnActionExecuting(ActionExecutingContext context)
{
    var actionDescriptor = context.ActionDescriptor as Microsoft.AspNetCore.Mvc.Controllers.ControllerActionDescriptor;

    var controllerName = actionDescriptor?.ControllerName;
    var actionName = actionDescriptor?.ActionName;
    var areaName = actionDescriptor?.RouteValues.TryGetValue("area", out var area) == true ? area : "";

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