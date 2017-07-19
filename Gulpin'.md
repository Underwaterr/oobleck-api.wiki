This helps me, conceptually:
https://ilikekillnerds.com/2014/07/copying-files-from-one-folder-to-another-in-gulp-js/

These are useful:<br>
`var merge = require('merge-stream')`<br>
`var runSequence = require('run-sequence')`

## Merge
```javascript
gulp.task('consolidate-common-css', function () {
   var tasks = []
   instances.forEach(function (instanceId) {
      tasks.push(gulp.src('whatever')
         .pipe(whatever())
   })
   return merge(tasks)
})
```