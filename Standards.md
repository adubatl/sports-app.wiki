So first off let me say that standards are something that we should build and talk about together. These are here so we can keep our code maintainable and clean. These guidelines should be something that we heavily try to do. Eventually we should put in place a linter so we can actually keep these accounted for. However, I do not think that is a priority. If things start to get messy, however, it may.

Please Feel free to add standards here, but do also read and discuss current standards.

### Editor
When it comes to some of these things having the right editor will help you immensely. I am a big fan of vim because of the customization it offers. It makes upholding these standards a piece of cake when you have packages like `vim-easy-align` and so on. I haven't touched VS Code but I heard that it was pretty bangin recently.

Whatever editor you do choose please make sure your tab spaces are set to 2 and not 4. I did this based on what was already there. If we want to update the tab spaces to 4 later on we can do that.

### Branches
Please follow the naming convention below when making new branches:
CardNumber_brief_feature_description

Ex. `1_implement_base_home_dashboard`

## Spacing
For now, unless we come to another decision there should always be a space before and after `:`, `=`, `{`, `}`, `(`, `)`, `=>`.

The decision for this is that it separates the code a lot more and allows for easier reading of said code.

Bad :  
`this.setState({password:input});`

Good :    
`this.setState( { password : input } );`  


I think a good exception for this is double braces for `jsx`. I think it is fine to have `{{ <code> }}`.
Another exception is when dealing with inline XML code. I don't think you should worry about putting spaces there. Alignment would be nice if possible.

## Multiline delimeters and Other Spacing
Common delimeters that you will see are `:`, `=>`, `=`, `(`, `)` and so on. These should try to be aligned vertically.

Bad :
```tsx
const LoginView = styled.View`
  display   : flex;
  flex-direction : column;
  align-items : center;
  justify-content : center;
  width: 100%;
  height : 100%;
`;
```

Good :
```tsx
const LoginView = styled.View`
  display         : flex;                                                                            
  flex-direction  : column;
  align-items     : center;
  justify-content : center;
  width           : 100%;
  height          : 100%;
`;
```

One additional thing is to also align the `from` for imports next to one another. This will make it easier to read packages and what is being imported.
 
Bad :  
```tsx
import styled from "styled-components/native";                                          
import { ImageBackground } from "react-native";
import { globalPadding } from "../Components/constants";
```

Good :  
```tsx
import styled              from "styled-components/native";                                          
import { ImageBackground } from "react-native";
import { globalPadding }   from "../Components/constants";
```  

## Curly Bois
Do people prefer to do new line braces or prefer having the opening brace on the same line as existing code?  
Basically:  
```
setState({  
...
})
```

vs

```
setState(
{
...
})
```

I, personally, am a fan of the newline style as I find it to be a lot easier to find matching braces, but I am going to leave this one up to further discussion.

## Single v Double Quotes
My preference is if it deals with styling then it is double and everything else is single.

## Functions
1) Always have a new line above the start of a function.
2) Always have a new line above any return calls.