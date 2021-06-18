Here is a simple example from README, showing how to get started writing an app.
```python
from aiogram_forms import forms, fields

class UserForm(forms.Form):
    """User profile data form"""
    name = fields.StringField('Name')
    language = fields.StringField('Language', choices=('English', 'Russian', 'Chinese'))
    email = fields.EmailField('Email')
```