# code idea

```python
def on_update():
	contents_new = get_contents()
	names_new = get_names()
	if contents_new != contents and names_new != names:
		name_new, name_old = get_diffrence(names_new,names)
		content = get_content(name_old)
		new_file(name_new, content)
	if contents_new != contents:
		content_new, content = get_diffrence(contents_new,contents)
		get_name(content)
		for file in files_in_same_dir:
			if file.get_name == name:
				file.content(content)
				contents = contents_new
				exit
	if names_new != names:
		name_new, name_old = get_diffrence(names_new,names)
		content = get_content(name_old)
		for file in files_in_same_dir:
			if file.content == content:
				file.rename(name_new)
				names = names_new
				exit


def get_contents()
    pass
```

