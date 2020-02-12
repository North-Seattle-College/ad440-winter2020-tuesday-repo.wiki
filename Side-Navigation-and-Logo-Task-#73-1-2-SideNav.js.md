1. In order for this component to work correctly, we need to install the reakit library.
* A. **npm install reakit**

2. In order to change the logo, please create a new image file (PNG type), and put it into the components folder
**./src/components**

3. Use a proper name for the imported file:
b. **import [logo] from './[logo.png]';**

4. Make sure that name of your file matches import function:
a. "**<img src={[logo]} className="[logo]" alt="[logo]"/>**"

5. In order to change the title on the side navigation please update title in this section:
a. **<span className="name">[PotO'Gold]</span>**

6. In order to update button names please do in these sections:
a.      **<FlatButton**
        **style={styles.tabLink}**
        **label="[Home]"**
        **labelStyle={styles.tabLabel}**
        **fullWidth/>**