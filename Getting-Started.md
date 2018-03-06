## Installation

```bash
npm install @juztcode/angular-auth --save
```
> Note: This will install package and save the dependency in your package.json file.

## Configure project

To use the library in your application you need to import the AuthModule in your AppModule and provide configuration.

```typescript
import {AuthModule} from '@juztcode/angular-auth';

const authConfig: AuthConfig = {
  persistTokensEnabled: true,
  refreshTokenEnabled: false, //optional feature see: Use refresh tokens
  userPermissionsEnabled: false, //optional feature see: Use user permissions
  loginUrl: LOGIN_URL,
  accessTokenExpiredResponseStatus: 403,
  accessTokenExpiredErrorCode: 4001,
};

@NgModule({
  imports: [
    AuthModule.forRoot(authConfig)
  ]
})
export class AppModule {}
```

To view response type click [here](#login-options)

## Use authentication

### Use AuthProvider

To use auth features you need to import AuthProvider.

```typescript
import {AuthProvider} from '@juztcode/angular-auth';

@Injectable()
export class LoginComponent {
  constructor(private authProvider: AuthProvider){}
}
```