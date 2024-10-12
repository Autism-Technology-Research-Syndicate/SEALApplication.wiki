# Explanation
In order to maintain consistent font family and size across screens as well as consecutive app launches, a context manager and async storage has been used to store the configuration. Thus, in order to use these configurations, we need to call the hook to retrieve the data.

Since react hooks can only be called inside a ReactFC, we need to create a function inside the defaultCSS files to pass the configurations and get the appropriate styling. Thus, each defaultCSS file must export a function that will return the stylesheet with the current configurations added.

This approach can be used to make further changes to the font settings is required.

------------------------

# Implementation instructions
In order to maintain consistent font size and dyslexic font across screens, make sure to follow the following steps:

1. Load the currently selected font configuration using `const {selectedFontConfig, setSelectedFontConfig} = useFontContext();`. Make sure to import useFontContext from FontContext.js from the contexts folder.
2. Import the getStyles function from the associated CSS in order to load the styles. Call this function using the selectedFontConfig as a parameter. Example: `const styles = getStyles(selectedFontConfig);`
3. In the associated CSS file, instead of exporting the stylesheet directly, create a function `getStyles` that will take in the font configuration as a parameter, get styles from the defaultCSS file and use these styles to implement individual styling. For reference, see [src/Screens/Settings/defaultCSS.tsx](https://github.com/Autism-Technology-Research-Syndicate/SEALApplication/blob/font-management/src/Screens/Settings/defaultCSS.tsx).
4. When implementing your own fontSize, make sure to multiply the desired fontSize by `fonstConfig.fontScale`.
5. Since the OpenDyslexic font used for dyslexic font does not support the fontWeight property, use `fontConfig.bold` or `textBold` from the defaultCSS instead.