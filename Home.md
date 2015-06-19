# Usage
This class was created for help decorate EditText with specify mask. For example you need type phone number to EditText, and want to create mask for it. Just create EditText and instance of MaskedTextWatcher. MaskedTextWatcher's constructor has to params: EditText and String, that is mask, for example: 

`    EditText editText = (EditText)findViewById(R.id.editText);   `
`    new MaskedTextWatcher(editText, "+*(***)***-**-**");    `

![ExampleGif](http://s9.postimg.org/8ni3p0427/output_z_Qtujo.gif).