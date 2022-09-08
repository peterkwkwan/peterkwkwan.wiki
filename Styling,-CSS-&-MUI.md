### Styling

We use exclusively CSS-in-JS using the [MUI styled API](https://mui.com/system/styled/), which is in turn built on-top of [emotion](https://github.com/emotion-js/emotion).

```
const Container = styled(`div`)(({ theme }) => ({
    width: `100%`,
    margin: `${theme.spacing(3)} 0 ${theme.spacing(1)}`,
    '&:hover': { marginTop: theme.spacing(2) },
}));
```

We can also pass custom props to our components. If you are overriding any MUI components, be sure to import the MUI component `Props` with an alias using the prefix 'Mui':
> `Mui[PROP_NAME]`

Example below:

```
import MuiMenuItem, { MenuItemProps as MuiMenuItemProps } from '@mui/material/MenuItem';

interface MenuItemProps extends MuiMenuItemProps {
    isGrouped?: boolean;
}

const MenuItem = styled(MuiMenuItem, { shouldForwardProp: (prop) => prop !== `isGrouped` })<MenuItemProps>(
    ({ theme, isGrouped }) => ({
        ...(isGrouped && { paddingLeft: theme.spacing(4) }),
        '&.Mui-selected': {
            background: `${theme.palette.primary.main} !important`,
            color: theme.palette.common.white,
        },
    })
);
```

**NOTE**
- `shouldForwardProp` needs to be included to avoid MUI errors in the console due to styling props from being passed down and creating invalid HTML attributes. 

### Responsiveness

We provide a few exported constants to help with identifying breakpoints:

```
// src/providers/themeProvider

export const largeDesktopBreakpoint: Breakpoint = `lg`;
export const desktopBreakpoint: Breakpoint = `md`;
export const tabletBreakpoint: Breakpoint = `sm`;
```

To use these constants, pair them with the `useMediaQuery` hook from MUI to determine the screen size.

Generally, try to use `breakpoints.up` ONLY and avoid `breakpoints.down`. This is to keep the DX (developer experience) consistent and code base easy to understand. 

`const isLargeDesktop = useMediaQuery(theme.breakpoints.up(largeDesktopBreakpoint));`


Using the above example, if we wanted to determine if a screen size is tablet or smaller, we simply need to write `!isLargeDesktop`.

```
// example.tsx

const isLargeDesktop = useMediaQuery(theme.breakpoints.up(largeDesktopBreakpoint))

. . .

return (
    if(!isLargeDesktop){
        <h1>Hi mobile users!</h1>
    }
    <div>
        <h1>Hello world! {isLargeDesktop && 'Hi desktop users!'}</h1>
    </div>
)
```

vs.

```
// example.tsx

const isLargeDesktop = useMediaQuery(theme.breakpoints.up(largeDesktopBreakpoint))
const isTabletOrMobile = useMediaQuery(theme.breakpoints.down(largeDesktopBreakpoint)

. . .

return (
    if(isTabletOrMobile){
        <h1>Hi mobile users!</h1>
    }
    <div>
        <h1>Hello world! {isLargeDesktop && 'Hi desktop users!'}</h1>
    </div>
)
```

The first method introduces less variables and no guess-work for the reader. The style is more straightforward; less variable tracking is required to understand the logic.


### MUI components

- Try to avoid using raw HTML elements (`<div>`, `<h1>`, `<span>`, etc.)
- Our components folder and MUI has ready-made elements designed specifically to handle 99% of use-cases
- MUI provides `base` components with minimal styling if you wish to do heavy styling customisation (such as [InputBase](https://mui.com/material-ui/api/input-base/))
- Feel free to create your own custom generic components and add them to the `components` folder if we don't have the one you need!