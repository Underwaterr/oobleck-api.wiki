This helps me, conceptually:
https://ilikekillnerds.com/2014/07/copying-files-from-one-folder-to-another-in-gulp-js/

These are useful for Gulp:<br>
`var merge = require('merge-stream')`<br>
`var runSequence = require('run-sequence')`

## Merge
When a Gulp task has multiple subtasks, but you still wanna return them all! 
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
## Run Sequence
Until Gulp 4, this lets you run things sequentially
```javascript
gulp.task('build', function() {
   runSequence('first-thing', ['second-parallel-1', 'second-parallel-2'], 'last-thing')
})
```