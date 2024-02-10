1.[Scenerio]

show pages  only after user is autheticated else show login and register
   
   
 @if(Route::has('login'))
    @auth 
    </li>          
//pages after autheticating user lies here
    </li>
@else
</li>
//login and register option lies here
</li>
@endauth 
@endif
               
2)To upload image/content from admin panel to database
//to do show follow the step.
1.make migration and model then write logic in controller to upload it in db 
   public function upload(Request $request){
        $doctor= new doctor;
        
        $image=$request->file;
        $imagename=time().'.'.$image->getClientoriginalExtension();

        $request->file->move('doctorimage',$imagename);
        $doctor->image=$imagename;
        $doctor->title=$request->title;// model=userform

        

        $doctor->save();
        return redirect()->back()->with('message','doctor added  successfully');
 
 ii)in web
 Route::Post('/updatebestagent', [UserController::class, 'updatebestagent'])->name('updatebestagent');
        
        
3) To change id status e.g approved, cancelled , in progress
public function approved($id){
        $data=appointment::find($id);

        $data->status='approve';
        $data->save();
        return redirect()->back();
    }

4) to update specific id I.e update,delete [here we use route model binding ]
1) in view
<td>
    <a class="btn btn-warning" href="{{route('updatedoctor',$doctor->id)}}">Update</a>
</td>
<td>
                            <a class="btn btn-danger" onclick="return confirm('Are You sure')" href="{{route('deletedoctor',$doctor->id)}}">Delete</a>
                        </td>
2) in web 
Route::get('/deletedoctor/{id}', 'deletedoctor')->name('deletedoctor');
3) in controller// this is very important 
i) deleting specific id 
public function deletedoctor($id){
        $data=doctor::find($id);
        $data->delete();
        return redirect()->back();
    }
ii) update specific id 
public function updatedoctor($id){
        $data= doctor::find($id);   
       
        return view('admin.update_doctor',compact('data'));
    }
5) editing specific id including file  
i) in controller 
 public function editdoctor(Request $request ,$id){
        $doctor=doctor::find($id);
        $doctor->name=$request->name;
        
        $image=$request->file;  //we store our recent image on $image variable
        if($image){
        
    $imagename=time().'.'.$image->getClientOriginalExtension();
        $request->file->move('doctorimage',$imagename);
        $doctor->image=$imagename;
        }
        $doctor->save();
        return redirect()->back()->with('message','doctor updated successfully');

    }
ii) in web 
Route::post('/editdoctor/{id}', 'editdoctor')->name('editdoctor');

in blade to post 

 <form action="{{route('editdoctor',$data->id)}}" method="POST" enctype="multipart/form-data">

6) to show message of indication to the user like updated successfully ,deleted successfully
 
@if(session()->has('message'))
            <div class="alert alert-success">
                <button type="button" class="close" data-dismiss="alert">
                    x
                </button>
                {{session()->get('message')}}
            </div>
@endif


7)some action that can be perform on model 

when retriving data from db and assign to blade 
1)doctor::all()
when retriving specific data from db and make changes on them
2)doctor::find()
3)when saving data to db //bestagent is a model name here
 $agent=new bestagent;

8)Add column to the existing migrations
step1:-
php artisan make:migration add_image_to_properties_table --table=properties
step2:-
and look documention to add column and finally do migration


9)when i have index page and inside index page i iclude three page using @incude then 
  @include('frontend.collection.bestagent',['agents' => $agents])
  
10) if a want to access only single column from row then 
      1st step.
Admin Controller 
public function messagereply($id){
        
        $datas = Contact::find($id);
        
        return view('admin.reply',compact('datas'));
    }
in blade we use if 
@if($datas)
                    <h1>Message</h1>
                    <p>{{ $datas->message }}</p>
                @else
                    <p>No message found for this ID</p>
                @endif
we can compact more than 1 single item 
,compact('name','email','password')
in blade
{{$totaluser}}---without using if foreach no need ,bascially when we need total user ,total contact etc.


#blade code for select and option and image uploa