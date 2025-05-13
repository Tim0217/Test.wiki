我要用Jquery來動態載入HTML呈現圖片,圖片目錄有.png檔, 也有.webp檔, 但只有.png檔會顯示, 而我確定瀏覽器有支援, 直接寫死HTML呈現 .webp也是可以的, 我懷疑是Jquery語法不支援, 但又不太可能, 請幫我看看問題出在那
程式如下

$('#activityDetailModal').modal('show');

if (fileExtension == 'webp') {
    $('#activityDetailModalDiv').html('<picture><source srcset="' + imagePath + '" type="image/webp" class="card-img-top"  /></picture>');
} else {
    $('#activityDetailModalDiv').html('<picture><img src="' + imagePath + '"  class="card-img-top" style="width: auto; height: auto;" /></picture>');
}

這個imagePath 值為/images/119/main119.png 或 /images/120/main120.webp