# Usage
This class was created for help decorate EditText with specify mask. For example you want type phone number in EditText, and want create mask for it. Just create EditText and instance of MaskedTextWatcher. MaskedTextWatcher's constructor has two parameters: EditText and String-mask, for example:

`    EditText editText = (EditText)findViewById(R.id.editText);   `
`    new MaskedTextWatcher(editText, "+*(***)***-**-**");    `

After every inserting the symbol in EditText it will add decorative symbols itself:

![ExampleGif](http://s9.postimg.org/8ni3p0427/output_z_Qtujo.gif).