Welcome to the cover-made-with-unity-in-iOS-Project wiki!

/*cover-made-with-unity-in-iOS-Project*/

- (void)showSplashWindow:(BOOL)show{
    if (show) {
        if (!_window2) {
            _window2 = [[UIWindow alloc] initWithFrame: [UIScreen mainScreen].bounds];
            [_window2 setBackgroundColor:[UIColor whiteColor]];
        }
        [_window2 setWindowLevel:UIWindowLevelStatusBar+1];
        [_window2 setRootViewController:_rootController];
        [_window2 setHidden:NO];
        
        //TODO:Add Animation
        
    } else {
        if (_window2) {
            [_window2 setHidden:YES];
        }
        [_window makeKeyAndVisible];
    }
}
