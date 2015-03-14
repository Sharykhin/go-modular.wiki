There is an opportunity to set default data for all templates if it's neccessary.

There are two methods which are responsible for shownig templates in the BaseController: Render and RenderView.

In the RenderView method, last parameter of Execute will be data:

```go
err = t.Execute(res,struct {
		  Data interface{}
		}{
		  Data: data,
		})
```

So if you want to add default data, which will be available from any template, just add it to struct:
```go
err = t.Execute(res,struct {
		  Data interface{}
                  BaseCss string
		}{
		  Data: data,
                  BaseCss: "style.css",
		})
```

The same for Render method:
```go
tmpl[templateView].ExecuteTemplate(res,"base", struct {
		Data interface{}
		Layout string
		}{
			Data: data,
			Layout: "base.html",	// Default for each template
		})
```

### Notice:
You can add more complex data such as other structs, etc.