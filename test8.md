這是一個loading mask的css,請幫我將整個圓圈, 包含裡面的字, 全部都顯示在最上方

.loading-mask {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(41, 40, 41, 0.44);
    z-index: 1000;
    display: flex;
    justify-content: center;
    align-items: center;
}

.loading-container {
    text-align: center;
}

.loading-circle {
    width: 80px;
    height: 80px;
    border: 5px solid #00698f; /* 加深Loading圈色 */
    border-top: 8px solid transparent;
    border-radius: 50%;
    animation: loading-circle 1.5s linear infinite;
    display: inline-block;
    vertical-align: middle;
}

.loading-text {
    font-size: 28px;
    color: #00698f; /* 加深Loading文字色 */
    display: inline-block;
    vertical-align: middle;
    margin-left: 10px;
}

  @keyframes loading-circle {
    0% {
        transform: rotate(0deg);
    }

    100% {
        transform: rotate(360deg);
    }
}