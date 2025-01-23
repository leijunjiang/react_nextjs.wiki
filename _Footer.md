
# React 
## Login

```typescript
import { Link } from 'react-router-dom';
import Auth from './Auth';
import { Link as MuiLink } from '@mui/material';

const Login = () => {
  return (
    <Auth submitLabel="Login" onSubmit={async () => { }}>
      <Link to="/signup" style={{ alignSelf: 'center' }}>
        <MuiLink component={Link} to="/signup">Don't have an account? Signup</MuiLink>
      </Link>
    </Auth >
  );
};

export default Login;


```


## Signup