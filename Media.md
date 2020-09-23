
Open Media Source

Lookup for embedded DOM nodes and open them as a popup. 
Will require permission to be set. 
Can allow for background play and downloading of the source.

```
javascript:(function(xs){ for(var i = 0;i < xs.length;++i){ if(xs[i].currentSrc){ return window.open(xs[i].currentSrc);}}})(document.querySelectorAll('audio,video'));
```

```javascript
(function(xs){
  for(var i = 0;i < xs.length;++i){
    if(xs[i].currentSrc){
      return window.open(xs[i].currentSrc);
    }
  }
})(document.querySelectorAll('audio,video'));
```