# Current form libraries in React Native

## [React Native Elements' Form](https://react-native-elements.github.io/react-native-elements/docs/0.19.1/forms.html)
They have `FormLabel`, `FormInput `and `FormValidationMessage` that are new styles for native components. They don't support handling form data.

## [tcomb-form-native](https://github.com/gcanti/tcomb-form-native)
They are what we're looking for.
They have a nice API to create a form:
```
var Person = t.struct({
  name: t.String,
  surname: t.maybe(t.String)
});
```
We can get all fields data as a single state
```
<Form
   ref="form"
   type={Person}
   value={this.state.value}
   onChange={this.onChange}
/>
```
They have supported many types such as `required field`, `optional field`, `numbers`, `booleans`, `dates`, or even `enums`. They allow us to define custom validators. They allow us to custom the UI.

There is only one "negative" thing that they've not had time to maintain the library since 2018.

## [Formik](https://jaredpalmer.com/formik/docs/guides/react-native#docsNav)
We will define a validationSchema on the top, that will change some parameter/class which we will use to handle the error appearance by ourself.

They also help us handleChange, handleBlur, handleSubmit, etc.

## [Formsy React](https://github.com/track0x1/formsy-react-native)
It's more flexible and easier to read then Formik for me.

## [React Hook Form](https://react-hook-form.com/)
This one is quite fancy. Yes, I like it.

## [Redux Forms](https://redux-form.com/8.3.0/docs/faq/reactnative.md/)
This one is linking to Redux.

# Which one should we use?
For the UI, I will create them on my own.

We have for candidates for forming data, we have 4 forms in total (Sign up, Sign in, Forgot password, Reset password). So we will use one by one.
