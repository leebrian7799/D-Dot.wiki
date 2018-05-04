Frontend Routes

    /login
    /signup
    /index
    /photos/new
    /photos/:photo_id
    /photos/:photo_id/edit

API Endpoints
users

    GET /api/users
    POST /api/users

session

    GET /api/session
    POST /api/session
    DELETE /api/session

photos

    GET /api/photos
    POST /api/photos
    GET /api/photos/:photo_id
    DELETE /api/photo/:photo_id


comments

    POST /api/photo/:photo/
    PATCH /api/pohto/:photo_id/:comment_id
    DELETE /api/photo/:photo_id/:comment_id

tags

    POST /api/tags
