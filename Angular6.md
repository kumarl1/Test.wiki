**Route:-**
1) Path  
2) component  
3) canActive  :-{path :'',Component :"",canActivate:[AuthGuard/"Guard Class name"]} // For router guards  
4) children :- -{path :'',Component :"",children:[ {path '',Component:""}]} // Load child route
5) LoadChildren  :-  {path:'recipes', loadChildren:"./recipes/recipes.module#RecipesModule"} // for lazy loading, path of module which need to load with#ClassName
6) canLoad 
7) preloadingstrategy:- 
@NgModule({
  imports: [RouterModule.forRoot(routes, { preloadingStrategy: PreloadAllModules })], // Define Preloading Strategies
  exports: [RouterModule],
  providers: [AppCustomPreloader]
})
export class AppRoutingModule { }


Note :- CanActive and canLoad both are interface.





