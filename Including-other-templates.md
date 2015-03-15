## Including other templates

Methods of BaseController Render and RenderView have third parameter ([]stirng), which is responsible for additional templates

Let's look on an example:

```go
if err := ctrl.Render(res, "other", []string{"include","modules/admin:appointments"}, struct {		
		Article string		
		Appointments int
	}{		
		Article: "Make a join",		
		Appointments: 188,
	}); err != nil {
		return err
	}
```

As you can see, in the third parametes there were used slice of strings (include,modules/admin:appointments).
According to these names BaseController tries to find files in the appropriates directories (e.x. application/views/include.html, and application/modules/views/appointments.html)