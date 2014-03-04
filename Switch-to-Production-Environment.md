Remember to precompile your assets before starting the server with:

    export RAILS_ENV=production
    bundle exec rake assets:precompile

If you don't do this in 'production' environment, you will get an error similar to:

    We're sorry, but something went wrong.
    
and in your logs:

    ActionView::Template::Error (application.css isn't precompiled):