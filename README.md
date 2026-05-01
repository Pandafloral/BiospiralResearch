# BiospiralResearch
A gateway to all Flora and Fauna.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sample</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('%2F%2A%20cyrillic%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTjYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0301%2C%20U%2B0400-045F%2C%20U%2B0490-0491%2C%20U%2B04B0-04B1%2C%20U%2B2116%3B%0D%0A%7D%0D%0A%2F%2A%20vietnamese%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTPYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0102-0103%2C%20U%2B0110-0111%2C%20U%2B0128-0129%2C%20U%2B0168-0169%2C%20U%2B01A0-01A1%2C%20U%2B01AF-01B0%2C%20U%2B0300-0301%2C%20U%2B0303-0304%2C%20U%2B0308-0309%2C%20U%2B0323%2C%20U%2B0329%2C%20U%2B1EA0-1EF9%2C%20U%2B20AB%3B%0D%0A%7D%0D%0A%2F%2A%20latin-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTLYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0100-02BA%2C%20U%2B02BD-02C5%2C%20U%2B02C7-02CC%2C%20U%2B02CE-02D7%2C%20U%2B02DD-02FF%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B1D00-1DBF%2C%20U%2B1E00-1E9F%2C%20U%2B1EF2-1EFF%2C%20U%2B2020%2C%20U%2B20A0-20AB%2C%20U%2B20AD-20C0%2C%20U%2B2113%2C%20U%2B2C60-2C7F%2C%20U%2BA720-A7FF%3B%0D%0A%7D%0D%0A%2F%2A%20latin%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTzYgA.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0000-00FF%2C%20U%2B0131%2C%20U%2B0152-0153%2C%20U%2B02BB-02BC%2C%20U%2B02C6%2C%20U%2B02DA%2C%20U%2B02DC%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B2000-206F%2C%20U%2B20AC%2C%20U%2B2122%2C%20U%2B2191%2C%20U%2B2193%2C%20U%2B2212%2C%20U%2B2215%2C%20U%2BFEFF%2C%20U%2BFFFD%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTjYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0301%2C%20U%2B0400-045F%2C%20U%2B0490-0491%2C%20U%2B04B0-04B1%2C%20U%2B2116%3B%0D%0A%7D%0D%0A%2F%2A%20vietnamese%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTPYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0102-0103%2C%20U%2B0110-0111%2C%20U%2B0128-0129%2C%20U%2B0168-0169%2C%20U%2B01A0-01A1%2C%20U%2B01AF-01B0%2C%20U%2B0300-0301%2C%20U%2B0303-0304%2C%20U%2B0308-0309%2C%20U%2B0323%2C%20U%2B0329%2C%20U%2B1EA0-1EF9%2C%20U%2B20AB%3B%0D%0A%7D%0D%0A%2F%2A%20latin-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTLYgFE_.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0100-02BA%2C%20U%2B02BD-02C5%2C%20U%2B02C7-02CC%2C%20U%2B02CE-02D7%2C%20U%2B02DD-02FF%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B1D00-1DBF%2C%20U%2B1E00-1E9F%2C%20U%2B1EF2-1EFF%2C%20U%2B2020%2C%20U%2B20A0-20AB%2C%20U%2B20AD-20C0%2C%20U%2B2113%2C%20U%2B2C60-2C7F%2C%20U%2BA720-A7FF%3B%0D%0A%7D%0D%0A%2F%2A%20latin%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Playfair%20Display%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fplayfairdisplay%2Fv39%2FnuFiD-vYSZviVYUb_rj3ij__anPXDTzYgA.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0000-00FF%2C%20U%2B0131%2C%20U%2B0152-0153%2C%20U%2B02BB-02BC%2C%20U%2B02C6%2C%20U%2B02DA%2C%20U%2B02DC%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B2000-206F%2C%20U%2B20AC%2C%20U%2B2122%2C%20U%2B2191%2C%20U%2B2193%2C%20U%2B2212%2C%20U%2B2215%2C%20U%2BFEFF%2C%20U%2BFFFD%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20300%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCAIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0460-052F%2C%20U%2B1C80-1C8A%2C%20U%2B20B4%2C%20U%2B2DE0-2DFF%2C%20U%2BA640-A69F%2C%20U%2BFE2E-FE2F%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20300%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCkIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0301%2C%20U%2B0400-045F%2C%20U%2B0490-0491%2C%20U%2B04B0-04B1%2C%20U%2B2116%3B%0D%0A%7D%0D%0A%2F%2A%20vietnamese%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20300%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCIIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0102-0103%2C%20U%2B0110-0111%2C%20U%2B0128-0129%2C%20U%2B0168-0169%2C%20U%2B01A0-01A1%2C%20U%2B01AF-01B0%2C%20U%2B0300-0301%2C%20U%2B0303-0304%2C%20U%2B0308-0309%2C%20U%2B0323%2C%20U%2B0329%2C%20U%2B1EA0-1EF9%2C%20U%2B20AB%3B%0D%0A%7D%0D%0A%2F%2A%20latin-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20300%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCMIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0100-02BA%2C%20U%2B02BD-02C5%2C%20U%2B02C7-02CC%2C%20U%2B02CE-02D7%2C%20U%2B02DD-02FF%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B1D00-1DBF%2C%20U%2B1E00-1E9F%2C%20U%2B1EF2-1EFF%2C%20U%2B2020%2C%20U%2B20A0-20AB%2C%20U%2B20AD-20C0%2C%20U%2B2113%2C%20U%2B2C60-2C7F%2C%20U%2BA720-A7FF%3B%0D%0A%7D%0D%0A%2F%2A%20latin%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20300%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyC0ITw.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0000-00FF%2C%20U%2B0131%2C%20U%2B0152-0153%2C%20U%2B02BB-02BC%2C%20U%2B02C6%2C%20U%2B02DA%2C%20U%2B02DC%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B2000-206F%2C%20U%2B20AC%2C%20U%2B2122%2C%20U%2B2191%2C%20U%2B2193%2C%20U%2B2212%2C%20U%2B2215%2C%20U%2BFEFF%2C%20U%2BFFFD%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCAIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0460-052F%2C%20U%2B1C80-1C8A%2C%20U%2B20B4%2C%20U%2B2DE0-2DFF%2C%20U%2BA640-A69F%2C%20U%2BFE2E-FE2F%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCkIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0301%2C%20U%2B0400-045F%2C%20U%2B0490-0491%2C%20U%2B04B0-04B1%2C%20U%2B2116%3B%0D%0A%7D%0D%0A%2F%2A%20vietnamese%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCIIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0102-0103%2C%20U%2B0110-0111%2C%20U%2B0128-0129%2C%20U%2B0168-0169%2C%20U%2B01A0-01A1%2C%20U%2B01AF-01B0%2C%20U%2B0300-0301%2C%20U%2B0303-0304%2C%20U%2B0308-0309%2C%20U%2B0323%2C%20U%2B0329%2C%20U%2B1EA0-1EF9%2C%20U%2B20AB%3B%0D%0A%7D%0D%0A%2F%2A%20latin-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCMIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0100-02BA%2C%20U%2B02BD-02C5%2C%20U%2B02C7-02CC%2C%20U%2B02CE-02D7%2C%20U%2B02DD-02FF%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B1D00-1DBF%2C%20U%2B1E00-1E9F%2C%20U%2B1EF2-1EFF%2C%20U%2B2020%2C%20U%2B20A0-20AB%2C%20U%2B20AD-20C0%2C%20U%2B2113%2C%20U%2B2C60-2C7F%2C%20U%2BA720-A7FF%3B%0D%0A%7D%0D%0A%2F%2A%20latin%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20400%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyC0ITw.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0000-00FF%2C%20U%2B0131%2C%20U%2B0152-0153%2C%20U%2B02BB-02BC%2C%20U%2B02C6%2C%20U%2B02DA%2C%20U%2B02DC%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B2000-206F%2C%20U%2B20AC%2C%20U%2B2122%2C%20U%2B2191%2C%20U%2B2193%2C%20U%2B2212%2C%20U%2B2215%2C%20U%2BFEFF%2C%20U%2BFFFD%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCAIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0460-052F%2C%20U%2B1C80-1C8A%2C%20U%2B20B4%2C%20U%2B2DE0-2DFF%2C%20U%2BA640-A69F%2C%20U%2BFE2E-FE2F%3B%0D%0A%7D%0D%0A%2F%2A%20cyrillic%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCkIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0301%2C%20U%2B0400-045F%2C%20U%2B0490-0491%2C%20U%2B04B0-04B1%2C%20U%2B2116%3B%0D%0A%7D%0D%0A%2F%2A%20vietnamese%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCIIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0102-0103%2C%20U%2B0110-0111%2C%20U%2B0128-0129%2C%20U%2B0168-0169%2C%20U%2B01A0-01A1%2C%20U%2B01AF-01B0%2C%20U%2B0300-0301%2C%20U%2B0303-0304%2C%20U%2B0308-0309%2C%20U%2B0323%2C%20U%2B0329%2C%20U%2B1EA0-1EF9%2C%20U%2B20AB%3B%0D%0A%7D%0D%0A%2F%2A%20latin-ext%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyCMIT5lu.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0100-02BA%2C%20U%2B02BD-02C5%2C%20U%2B02C7-02CC%2C%20U%2B02CE-02D7%2C%20U%2B02DD-02FF%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B1D00-1DBF%2C%20U%2B1E00-1E9F%2C%20U%2B1EF2-1EFF%2C%20U%2B2020%2C%20U%2B20A0-20AB%2C%20U%2B20AD-20C0%2C%20U%2B2113%2C%20U%2B2C60-2C7F%2C%20U%2BA720-A7FF%3B%0D%0A%7D%0D%0A%2F%2A%20latin%20%2A%2F%0D%0A%40font-face%20%7B%0D%0A%20%20font-family%3A%20%27Raleway%27%3B%0D%0A%20%20font-style%3A%20normal%3B%0D%0A%20%20font-weight%3A%20700%3B%0D%0A%20%20font-display%3A%20swap%3B%0D%0A%20%20src%3A%20url%28https%3A%2F%2Ffonts.gstatic.com%2Fs%2Fraleway%2Fv36%2F1Ptug8zYS_SKggPNyC0ITw.woff2%29%20format%28%27woff2%27%29%3B%0D%0A%20%20unicode-range%3A%20U%2B0000-00FF%2C%20U%2B0131%2C%20U%2B0152-0153%2C%20U%2B02BB-02BC%2C%20U%2B02C6%2C%20U%2B02DA%2C%20U%2B02DC%2C%20U%2B0304%2C%20U%2B0308%2C%20U%2B0329%2C%20U%2B2000-206F%2C%20U%2B20AC%2C%20U%2B2122%2C%20U%2B2191%2C%20U%2B2193%2C%20U%2B2212%2C%20U%2B2215%2C%20U%2BFEFF%2C%20U%2BFFFD%3B%0D%0A%7D');
        
        :root {
            --primary: #2c5e2a;
            --secondary: #6b923b;
            --accent: #c8d8b8;
        }
        
        body {
            font-family: 'Raleway', sans-serif;
            background-color: #f9f9f7;
            color: #333;
        }
        
        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
        }
        
        .hero-gradient {
            background: linear-gradient(135deg, rgba(44,94,42,0.9) 0%, rgba(107,146,59,0.9) 100%);
        }
        
        .spiral-bg {
            background-image: url('https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/f52c5c23-c412-4e89-8f00-e9c9547f933f.png');
            background-size: contain;
            background-position: center;
            background-repeat: no-repeat;
        }
        
        .card-hover {
            transition: all 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        
        .animate-spin-slow {
            animation: spin 20s linear infinite;
        }
        
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="min-h-screen">
    <!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-6 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <div class="w-10 h-10 rounded-full spiral-bg"></div>
                <h1 class="text-xl font-bold text-gray-800">BioSpiral Research</h1>
            </div>
            <div class="hidden md:flex items-center space-x-8">
                <a href="#home" class="text-gray-800 hover:text-green-700">Home</a>
                <a href="#research" class="text-gray-800 hover:text-green-700">Research</a>
                <a href="#team" class="text-gray-800 hover:text-green-700">Team</a>
                <a href="#publications" class="text-gray-800 hover:text-green-700">Publications</a>
                <a href="#contact" class="bg-green-700 text-white px-4 py-2 rounded hover:bg-green-800 transition">Contact</a>
            </div>
            <button class="md:hidden focus:outline-none">
                <svg class="w-6 h-6 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                </svg>
            </button>
        </div>
    </nav>

    <section id="home" class="hero-gradient text-white py-20">
        <div class="container mx-auto px-6 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 mb-10 md:mb-0">
                <h1 class="text-4xl md:text-5xl font-bold mb-6">Exploring the Spirals of Biodiversity</h1>
                <p class="text-xl mb-8">Biodiversity encompasses the variety of life at different levels, including genetic diversity (variation within a species), species diversity (number and variety of species), and ecosystem diversity (variety of habitats and ecosystems). This refers to the variety of ecosystems, like forests, grasslands, wetlands, and oceans, and the interactions between the living organisms and their environment within those ecosystems.</p>
                <a href="CODE 2.html" class="bg-white text-green-700 px-6 py-3 rounded font-medium hover:bg-opacity-90 transition inline-block">Discover Our Research</a>
            </div>
            <div class="md:w-1/2 flex justify-center">
                <div class="relative w-64 h-64 md:w-80 md:h-80">
                    <img src="https://i.guim.co.uk/img/media/b00a6f2773f3fa95b1b0e451a2770c0abb00eefe/0_63_3255_1953/master/3255.jpg?width=1200&height=900&quality=85&auto=format&fit=crop&s=fd22e5956b17d46b8404eacd6202c5aa" 
                         alt="Golden ratio spiral pattern overlaying diverse biological specimens including nautilus shell, sunflower, and hurricane formation"
                         class="w-full h-full rounded-full shadow-xl border-4 border-white animate-wide-slow">
                    <div class="absolute -bottom-4 left-1/2 transform -translate-x-1/2 bg-white text-green-700 px-4 py-2 rounded-full shadow-lg font-medium whitespace-nowrap">
                        Founded 2025
                    </div>
                </div>
            </div>
        </div>
    </section>

    <div class="w-full py-12 overflow-hidden">
        <left>
        COMPUTATIONAL ANALYSIS
    </left>
    </div>
    <div>
    <right>
       <b>MATHEMATICAL MODELLING</b> 
    </right>
    </div>
        <div class="animate-spin-slow w-40 h-40 mx-auto">
            <img src="https://www.researchgate.net/publication/315653518/figure/fig1/AS:616372191100934@1523965990327/A-composite-inflorescence-of-Gerbera-hybrida-showing-spiral-phyllotaxis-of-emerging.png"  ALIGN="center"
                 alt="Stylized representation of mathematical spiral patterns intersecting with biological structures"
                 class="w-full h-full rounded-full shadow-xl border-4 border-white">
        </div>
    </div>
    </script>
    </div>

    <div>
    <section id="research" class="py-20 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-16 text-gray-800">Our Research Focus</h2>
            
            <div class="grid md:grid-cols-3 gap0">
                <div class="bg-green-50 p-8 rounded-xl card-hover">
                    <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/9e16f2e6-fcea-486a-baaf-5a2d2c20401c.png" alt="Icon representing mathematical modeling of biological systems" class="w-10 h-10">
                    </div>
                    <h3 class="text-xl font-bold mb-3 text-gray-800">Mathematical Modeling</h3>
                    <p class="text-gray-600">Developing novel algorithms to quantify spiral patterns in species distribution and population dynamics.</p>
                </div>
                
                <div class="bg-green-50 p-6 rounded-xl card-hover">
                    <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/0086c47d-8b86-44b6-a8e6-78a67daa5c25.png" alt="Icon representing ecosystem analysis with fractal geometry" class="w-10 h-10">
                    </div>
                    <h3 class="text-xl font-bold mb-3 text-gray-800">Ecosystem Analysis</h3>
                    <p class="text-gray-600">Mapping fractal relationships between micro and macro ecosystems across latitude gradients.</p>
                </div>
                
                <div class="bg-green-50 p-8 rounded-xl card-hover">
                    <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
                        <img src="https://images.unsplash.com/photo-1568364956618-48ca5449740f?q=80&w=1180&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D">
                    </div>
                    <h3 class="text-xl font-bold mb-3 text-gray-800">Conservation Applications</h3>
                    <p class="text-gray-600">Applying spiral patterns to predict biodiversity hotspots and optimize protected area networks.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section id="team" class="py-20 bg-gray-50">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-16 text-gray-800">Research Team</h2>
            
            <div class="grid md:grid-cols-4 gap-8">
                <!-- Team Member 1 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="relative pb-[100%]">
                        <img src="https://images.unsplash.com/photo-1631203883080-9e5338ebcf2d?q=80&w=1532&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" 
                             alt="Portrait of Dr. Shambhavi Shreya, Professor of Biomathematics" 
                             class="absolute h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg mb-1 text-gray-800">Dr. Shambhavi Shreya</h3>
                        <p class="text-green-700 text-sm mb-3">Principal Investigator</p>
                        <p class="text-gray-600 text-sm">Specializes in Biodeversity Recources.</p>
                    </div>
                </div>
                
                <!-- Team Member 2 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="relative pb-[100%]">
                        <img src="https://plus.unsplash.com/premium_photo-1661434930114-dcccc9b3b9db?q=80&w=1770&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" 
                             alt="Portrait of Dr. Shivangi, Data Scientist with short black hair and smiling expression" 
                             class="absolute h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg mb-1 text-gray-800">Dr. Shivangi</h3>
                        <p class="text-green-700 text-sm mb-3">Computational Biologist</p>
                        <p class="text-gray-600 text-sm">Develops algorithms for pattern recognition in biodiversity data.</p>
                    </div>
                </div>
                
                <!-- Team Member 3 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="relative pb-[100%]">
                        <img src="https://plus.unsplash.com/premium_photo-1723672919439-c37b99155360?q=80&w=1715&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" 
                             alt="Portrait of Dr. Shivanshi Pandey, Field Ecologist wearing a sunhat and outdoor vest" 
                             class="absolute h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg mb-1 text-gray-800">Dr. Shivanshi Pandey</h3>
                        <p class="text-green-700 text-sm mb-3">Zoologist and Space Scientist</p>
                        <p class="text-gray-600 text-sm">Working at ISRO and Conducting ground validation of spiral biodiversity patterns.</p>
                    </div>
                </div>
                
                <!-- Team Member 4 -->
                <div class="bg-white rounded-lg overflow-hidden shadow-md card-hover">
                    <div class="relative pb-[100%]">
                        <img src="https://s3.amazonaws.com/s3.timetoast.com/public/uploads/photo/12009108/image/565f7068e6f159a437aa55809252a5b7" 
                             alt="Portrait of Walter G. Rosen, Biologist and ecologist, National Academy of Sciences" 
                             class="absolute h-full w-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg mb-1 text-gray-800">Walter G. Rosen</h3>
                        <p class="text-green-700 text-sm mb-3">Biologist and ecologist</p>
                        <p class="text-gray-600 text-sm">National Academy of Sciences</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Publications Section -->
    <section id="publications" class="py-20 bg-white">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-center mb-16 text-gray-800">Key Publications</h2>
            
            <div class="max-w-4xl mx-auto">
                <!-- Publication 1 -->
                <div class="mb-8 pb-8 border-b border-gray-200">
                    <h3 class="text-xl font-bold mb-2 text-green-700">"UNEP-GEF-MoEFCC ABS PROJECT"</h3>
                    <p class="text-sm text-gray-500 mb-3">United Nations environment Programme| 2018 </p>
                    <p class="text-gray-600">This project is being implemented in 10 states of India namely Andhra Pradesh, Gujarat, Goa, Karnataka, Odisha, Telangana, Tripura, West Bengal, Himachal Pradesh and Sikkim.</p>
                    <a href="http://nbaindia.org/unep-gef/index.html" class="inline-block mt-3 text-green-700 hover:underline">Read Abstract →</a>
                </div>
                
                <!-- Publication 2 -->
                <div class="mb-8 pb-8 border-b border-gray-200">
                    <h3 class="text-xl font-bold mb-2 text-green-700">"Consistent patterns of common species across tropical tree communities"</h3>
                    <p class="text-sm text-gray-500 mb-3">Declan M.L.Cooper, Simon Lewis, Martin J.P. Sullivian, Paulo Inácio Prado | 2024 </p>
                    <p class="text-gray-600">Demonstrating how spiral patterns emerge in marine biodiversity across ocean currents.</p>
                    <a href="https://www.researchgate.net/publication/377301074_Consistent_patterns_of_common_species_across_tropical_tree_communities#read" class="inline-block mt-3 text-green-700 hover:underline">Read Abstract →</a>
                </div>
                
                <!-- Publication 3 -->
                <div class="mb-8">
                    <h3 class="text-xl font-bold mb-2 text-green-700">"Mathematical Modeling of Biodiversity Spirals"</h3>
                    <p class="text-sm text-gray-500 mb-3">Journal of Theoretical Biology | 2020 | DOI: 10.1016/j.jtbi.2020.110486</p>
                    <p class="text-gray-600">Framework for quantifying spiral parameters in species-area relationships.</p>
                    <a href="#" class="inline-block mt-3 text-green-700 hover:underline">Read Abstract →</a>
                </div>
                
                <div class="text-center mt-12">
                    <a href="#" class="inline-block bg-green-700 text-white px-6 py-3 rounded hover:bg-green-800 transition">View All Publications</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-green-800 text-white">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center">
                <h2 class="text-3xl font-bold mb-6">Join Our Research Network</h2>
                <p class="text-xl mb-10 max-w-2xl mx-auto">We collaborate with universities, research institutions, and conservation organizations worldwide to study these fascinating patterns of nature.</p>
                
                <div>
                    <a href="https://docs.google.com/forms/d/1lbk3dQNLNK5eF4s_DjlU186vYgpUxBew6h2mxRYxxSw/edit" class="inline-block bg-white text-green-800 px-8 py-4 rounded-lg font-medium hover:bg-opacity-90 transition mr-4 mb-4">Suggestions!!?</a>
                    <a href="#" class="inline-block border-2 border-white text-white px-8 py-4 rounded-lg font-medium hover:bg-white hover:text-green-800 transition">Book a Seminar</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row justify-between">
                <div class="mb-8 md:mb-0">
                    <div class="flex items-center space-x-2 mb-4">
                        <div class="w-8 h-8 rounded-full spiral-bg"></div>
                        <h2 class="font-bold">BioSpiral Research</h2>
                    </div>
                    <p class="max-w-md text-gray-400">An initiative of the University Research Program in Ecological Mathematics studying fractal patterns in biological diversity.</p>
                </div>
                
                <div class="grid grid-cols-2 md:grid-cols-3 gap-8">
                    <div>
                        <h3 class="font-bold mb-4">Research</h3>
                        <ul class="space-y-2">
                            <li><a href="#" class="text-gray-400 hover:text-white">Projects</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Methodology</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Data Portal</a></li>
                        </ul>
                    </div>
                    
                    <div>
                        <h3 class="font-bold mb-4">Connect</h3>
                        <ul class="space-y-2">
                            <li><a href="#" class="text-gray-400 hover:text-white">Newsletter</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Events</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Media</a></li>
                        </ul>
                    </div>
                    
                    <div>
                        <h3 class="font-bold mb-4">University</h3>
                        <ul class="space-y-2">
                            <li><a href="#" class="text-gray-400 hover:text-white">Biology Dept</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Math Dept</a></li>
                            <li><a href="#" class="text-gray-400 hover:text-white">Research Office</a></li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-800 mt-12 pt-8 flex flex-col md:flex-row justify-between items-center">
                <p class="text-gray-500 mb-4 md:mb-0">© 2023 BioSpiral Research. All rights reserved.</p>
                <div class="flex space-x-6">
                    <a href="#">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/2b9a19e9-6729-447c-bab4-9579d14f9688.png" alt="Twitter social media icon" class="w-6 h-6">
                    </a>
                    <a href="#">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/b81393e4-f1bf-410b-9478-03da592bc54b.png" alt="LinkedIn social media icon" class="w-6 h-6">
                    </a>
                    <a href="#">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/66479c58-5d2d-483d-8e23-e6eeec7cf4d1.png" alt="YouTube social media icon" class="w-6 h-6">
                    </a>
                    <a href="#">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/96933b69-0278-4bfb-bf76-ccb014e39c5b.png" alt="ORCID researcher profile icon" class="w-6 h-6">
                    </a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <button id="backToTop" class="fixed bottom-6 right-6 bg-green-700 text-white p-3 rounded-full shadow-lg opacity-0 invisible transition-all duration-300">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M14.707 12.707a1 1 0 01-1.414 0L10 9.414l-3.293 3.293a1 1 0 01-1.414-1.414l4-4a1 1 0 011.414 0l4 4a1 1 0 010 1.414z" clip-rule="evenodd" />
        </svg>
    </button>

    <script>
        // Back to top button functionality
        const backToTopButton = document.getElementById('backToTop');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTopButton.classList.remove('invisible', 'opacity-0');
                backToTopButton.classList.add('visible', 'opacity-100');
            } else {
                backToTopButton.classList.remove('visible', 'opacity-100');
                backToTopButton.classList.add('invisible', 'opacity-0');
            }
        });
        
        backToTopButton.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });

        // Mobile menu functionality would go here
    </script>
</body>
</html>
