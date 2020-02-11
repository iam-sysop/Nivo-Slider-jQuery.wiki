## Nivo Slider 

### Settings

Nivo Slider has plenty of settings to fiddle with. Below is an example of the code with all available options and their defaults:

`#slider` refers to the wrapping element containing the slider content items.

```javascript
$('#slider').nivoSlider({ 
    effect: 'random',
    slices: 15,
    boxCols: 8,
    boxRows: 4,
    animSpeed: 500,
    pauseTime: 3000,
    startSlide: 0,
    directionNav: true,
    controlNav: true,
    controlNavThumbs: false,
    pauseOnHover: true,
    manualAdvance: false,
    prevText: 'Prev',
    nextText: 'Next',
    randomStart: false,
    beforeChange: function(){},     // function(slideIndex, runtimeVars, options)
    afterChange: function(){},      // function(slideIndex, runtimeVars, options)
    slideshowEnd: function(){},     // function(slideIndex, runtimeVars, options)
    lastSlide: function(){},        // function(slideIndex, runtimeVars, options)
    afterInit: function(){},        // function(slideIndex, runtimeVars, options)
    afterLoad: function(){},        // function(runtimeVars, options)
    onPrevSlide: function(){},      // function(slideIndex, runtimeVars, options)
    onNextSlide: function(){}       // function(slideIndex, runtimeVars, options)
});
```

The effect parameter can be any of the following:

`random`, 
`fade`, 
`fold`, 
`sliceDown`, 
`sliceDownLeft`, 
`sliceUp`, 
`sliceUpLeft`, 
`sliceUpDown`, 
`sliceUpDownLeft`, 
`slideInRight`, 
`slideInLeft`, 
`boxRandom`, 
`boxRain`, 
`boxRainReverse`, 
`boxRainGrow`, 
`boxRainGrowReverse` 

The slider also exposes several callback events.

| Callback Name | Details |
| -------------:| ------- |
| `beforeChange` | Occurs before slide transition triggered<br>returns `currentSlide`, `vars`, `options` |
| `afterChange` | Occurs after slide transition completes<br>returns  `currentSlide`, `vars`, `options` |
| `slideShowEnd` | Occurs after slide show completes<br>returns  `currentSlide`, `vars`, `options` |
| `lastSlide` | Occurs after last slide in rotation transition completes<br>returns  `currentSlide`, `vars`, `options` |
| `afterInit` | Occurs after slider has loaded, but before slider would autostart<br>returns  `currentSlide`, `vars`, `options` |
| `afterLoad` | Occurs after slider has loaded, and after slider autostarts<br>returns  `vars`, `options` |
| `onPrevSlide` | Occurs prior to "previous" or "backward" slide direction change occurs<br>returns  `currentSlide`, `vars`, `options` |
| `onNextSlide` | Occurs prior to "next" or "forward" slide direction change occurs<br>returns  `currentSlide`, `vars`, `options` |

Callback Return Data:<br>
**`options`**: javascript object reflecting "current settings" object above.<br>
**`vars`**: javascript object containing following properties: `currentSlide` (integer), `currentImage` (string), `totalSlides` (integer), `running` (boolean), `paused` (boolean), `stop` (boolean), `controlNavEl` (false or jQuery object).
