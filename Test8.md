我有一個asp.net core mvc網站, 使用 .NET8版本, 並且有使用Area功能, Area中有許多Controller,我設計了一個BaseController, 若有異常,就重新轉址到Error頁面
我的程式如下
 public override void OnActionExecuting(ActionExecutingContext context) {
  

   
     string adAccount = getUserAdAccount();
     if (!string.IsNullOrEmpty(adAccount)) {

         var hrUser = hrUserManager.getByLoginIdAtWork(adAccount);
         if (!string.IsNullOrEmpty(hrUser.workId) && !string.IsNullOrEmpty(hrUser.officeMail)) {
             ViewBag.currentUserRole = getCurrentUserRole();
         } else {
             context.Result = new RedirectToActionResult("Error", "Home", new { area = "" });
             return;
         }
         base.OnActionExecuting(context);
     } else {
         context.Result = new RedirectToActionResult("Error", "Home", new { area = "" });
         return;
     }
 }
但當我workId為空值進行轉址時, 會一直重複轉址, 一直重複進入BaseController的  OnActionExecuting
最後顯示: localhost將您重新導向的次數過多。